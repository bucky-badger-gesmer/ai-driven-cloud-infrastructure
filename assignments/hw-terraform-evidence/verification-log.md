# Terraform HW verification log

Account 762760349846, region us-east-1, 2026-11-25. Repo commit `0adb83d`. All commands run with `AWS_PROFILE=aaron@gesm4267 AWS_REGION=us-east-1`.

## Apply

- `terraform plan -out website.tfplan` → `Plan: 33 to add, 0 to change, 0 to destroy.` (`plan.log`)
- `terraform apply website.tfplan` → 32 created; `aws_vpc_security_group_ingress_rule.db_mysql_from_web` failed: `InvalidParameterValue: Invalid rule description` (apostrophe in "web servers'"). (`apply.log`)
- Fixed the description (`0adb83d`), `terraform apply` → `Plan: 1 to add` / `Apply complete! Resources: 1 added, 0 changed, 0 destroyed.` (`apply-fix.log`)

## 1. Terraform outputs

```
$ terraform output
alb_dns_name = "seis616-tf-alb-1372724226.us-east-1.elb.amazonaws.com"
alb_url = "http://seis616-tf-alb-1372724226.us-east-1.elb.amazonaws.com"
instance1_public_ip = "32.202.158.33"
instance2_public_ip = "44.201.203.215"
rds_endpoint = "seis616-tf-mysql.c6to8euw2plx.us-east-1.rds.amazonaws.com"
rds_port = 3306
```

## 2. Subnets: one public + one private in each of two AZs

```
$ aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-0d7750c439505339e ...
|  seis616-tf-public-a  |  10.0.0.0/24 |  us-east-1a |  True  |  subnet-03a24c65223ec24b3  |
|  seis616-tf-public-b  |  10.0.1.0/24 |  us-east-1b |  True  |  subnet-01be5a484263527e0  |
|  seis616-tf-private-a |  10.0.2.0/24 |  us-east-1a |  False |  subnet-0589a5f75ba1d495e  |
|  seis616-tf-private-b |  10.0.3.0/24 |  us-east-1b |  False |  subnet-05b27e48ef7689cc4  |
```

Columns: name, CIDR, AZ, MapPublicIpOnLaunch, subnet ID.

```
$ aws ec2 describe-route-tables --filters Name=vpc-id,Values=vpc-0d7750c439505339e ...
|  None (VPC main)      |  10.0.0.0/16->local                                    |  (none)                                              |
|  seis616-tf-private-rt|  10.0.0.0/16->local                                    |  subnet-05b27e48ef7689cc4, subnet-0589a5f75ba1d495e  |
|  seis616-tf-public-rt |  10.0.0.0/16->local, 0.0.0.0/0->igw-077aaf93e95ba01f1  |  subnet-01be5a484263527e0, subnet-03a24c65223ec24b3  |

$ aws ec2 describe-nat-gateways --filter Name=vpc-id,Values=vpc-0d7750c439505339e --query 'length(NatGateways)'
0
```

## 3. Web servers: one per public subnet, named from input variables

`terraform.tfvars`: `instance1_name = "seis616-web-1"`, `instance2_name = "seis616-web-2"`.

```
$ aws ec2 describe-instances --filters Name=vpc-id,Values=vpc-0d7750c439505339e ...
|  seis616-web-2|  i-05f09fa033000be08 |  running |  subnet-01be5a484263527e0 |  us-east-1b |  44.201.203.215  |  ami-0aacbf72109c53c0c  |
|  seis616-web-1|  i-03c61dddb8313a7fd |  running |  subnet-03a24c65223ec24b3 |  us-east-1a |  32.202.158.33   |  ami-0aacbf72109c53c0c  |
```

Public IPs match `instance1_public_ip` / `instance2_public_ip`.

Variable check (nothing applied):

```
$ terraform plan -var instance1_name=renamed-1
  # aws_instance.web1 will be updated in-place
          ~ "Name" = "seis616-web-1" -> "renamed-1"
Plan: 0 to add, 1 to change, 0 to destroy.
```

## 4. Security groups

| Group             | ID                   |
| ----------------- | -------------------- |
| seis616-tf-alb-sg | sg-0f2c3e33536252a11 |
| seis616-tf-db-sg  | sg-07e440b929283fa83 |
| seis616-tf-web-sg | sg-019cba5d801fef305 |

```
$ aws ec2 describe-security-group-rules --filters Name=group-id,Values=<the three groups> ...
GroupId               Egress Proto From  To    Source/Dest            Description
sg-019cba5d801fef305  True   -1    -1    -1    0.0.0.0/0              All outbound (dnf, S3, SSM, MySQL)
sg-019cba5d801fef305  False  tcp   80    80    0.0.0.0/0              HTTP from anywhere
sg-07e440b929283fa83  False  tcp   3306  3306  sg-019cba5d801fef305   MySQL from the web server security group only
sg-0f2c3e33536252a11  True   tcp   80    80    sg-019cba5d801fef305   HTTP to the web servers
sg-0f2c3e33536252a11  False  tcp   80    80    0.0.0.0/0              HTTP from anywhere
```

- Web SG: port 80 from anywhere.
- DB SG: the only rule is 3306 from the web SG (a group reference, no CIDR).

## 5. RDS MySQL in the private subnets

```
$ aws rds describe-db-instances --db-instance-identifier seis616-tf-mysql ...
|  Endpoint   |  seis616-tf-mysql.c6to8euw2plx.us-east-1.rds.amazonaws.com   |
|  Engine     |  mysql                                                       |
|  Port       |  3306                                                        |
|  Public     |  False                                                       |
|  SG         |  sg-07e440b929283fa83                                        |
|  Status     |  available                                                   |
|  SubnetGroup|  seis616-tf-db-subnets                                       |
|  Subnets    |  subnet-0589a5f75ba1d495e, subnet-05b27e48ef7689cc4          |
|  Version    |  8.4.11                                                      |
```

Subnet group = both private subnets. Endpoint matches `rds_endpoint`.

## 6. Load balancer

```
$ aws elbv2 describe-target-health --target-group-arn <seis616-tf-web-tg>
|  i-05f09fa033000be08 |  healthy  |
|  i-03c61dddb8313a7fd |  healthy  |

$ for i in $(seq 10); do curl -s http://seis616-tf-alb-1372724226.us-east-1.elb.amazonaws.com | grep -o 'instance i-...'; done | sort | uniq -c
   4 instance i-03c61dddb8313a7fd
   6 instance i-05f09fa033000be08

$ curl -o /dev/null -w '%{http_code}' http://32.202.158.33/    → 200
$ curl -o /dev/null -w '%{http_code}' http://44.201.203.215/   → 200
```

## 7. Database reachability

From web1 via SSM Run Command:

```
$ aws ssm send-command --instance-ids i-03c61dddb8313a7fd --document-name AWS-RunShellScript \
    --parameters "commands=[\"timeout 5 bash -c '</dev/tcp/seis616-tf-mysql.c6to8euw2plx.us-east-1.rds.amazonaws.com/3306' && echo TCP_3306_OPEN ...\"]"
Success	TCP_3306_OPEN from ip-10-0-0-53.ec2.internal
```

From the workstation (outside the VPC):

```
$ dig +short seis616-tf-mysql.c6to8euw2plx.us-east-1.rds.amazonaws.com
10.0.2.34
$ nc -z -G 5 seis616-tf-mysql.c6to8euw2plx.us-east-1.rds.amazonaws.com 3306
TCP_3306 unreachable from workstation
```

## 8. Published code is what was tested

```
$ git clone https://github.com/bucky-badger-gesmer/seis616-terraform-website.git && cd seis616-terraform-website
$ git log --oneline -1
0adb83d fix: remove apostrophe from db security group rule description
$ terraform init && terraform plan -state=<original>/terraform.tfstate
No changes. Your infrastructure matches the configuration.
```
