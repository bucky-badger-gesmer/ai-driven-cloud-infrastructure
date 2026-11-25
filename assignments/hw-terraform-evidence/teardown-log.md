# Terraform HW teardown log

Account 762760349846, region us-east-1, 2026-11-25.

```
$ terraform destroy -auto-approve
Destroy complete! Resources: 33 destroyed.

$ terraform state list | wc -l
0
```

Full output in `destroy.log`.

## Sweep

| Check                                                                      | Result                                         |
| -------------------------------------------------------------------------- | ---------------------------------------------- |
| EC2 instances tagged `Project=seis616-terraform-website`, not terminated   | 0 (both `terminated`)                          |
| EBS volumes `vol-0f882d3aebdec5e58`, `vol-0e8c26ba4045b7c27`               | `InvalidVolume.NotFound`                       |
| VPC `vpc-0d7750c439505339e`                                                | `InvalidVpcID.NotFound`                        |
| Security groups `seis616-tf-*`                                             | 0                                              |
| Security group rules                                                       | `InvalidSecurityGroupRuleId.NotFound`          |
| RDS instance `seis616-tf-mysql`                                            | 0                                              |
| RDS snapshots / automated backups                                          | 0 / `DBInstanceAutomatedBackupNotFound`        |
| DB subnet group `seis616-tf-db-subnets`                                    | `DBSubnetGroupNotFoundFault`                   |
| Load balancer `seis616-tf-alb` / target group `seis616-tf-web-tg`          | `LoadBalancerNotFound` / `TargetGroupNotFound` |
| Secrets Manager (incl. pending deletion)                                   | none                                           |
| IAM role `seis616-tf-web-role` / instance profile `seis616-tf-web-profile` | `NoSuchEntity`                                 |
| Elastic IPs                                                                | 0                                              |
| CloudWatch log groups `seis616-tf*`                                        | none                                           |

Note: the Resource Groups Tagging API still listed the terminated instances, deleted volumes and SG rule IDs right after destroy. That index lags; describing each resource directly confirmed they are gone.
