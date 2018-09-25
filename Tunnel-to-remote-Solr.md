```
ssh -i ~/.ssh/rialto.pem -L 8984:<SOLR_PRIVATE_IP>:8983 -N ec2-user@<BASTION DNS>
```
Then you can reach the solr console at: http://localhost:8984/solr