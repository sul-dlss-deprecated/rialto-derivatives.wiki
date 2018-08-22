```
ssh -i ~/.ssh/rialto.pem -L 9999:rialto-dev.clqwjadk8neo.us-west-2.neptune.amazonaws.com:8182 -N ec2-user@<bastion host>
```

```
curl -X POST --data-binary 'query=select ?s ?p ?o where {?s ?p ?o} limit 10' http://localhost:9999/sparql
```
OR
```
curl -X POST -d@text.txt http://localhost:9999/sparql
```

Count of the triples:
```
 curl -X POST --data-binary 'query=select (COUNT(?s) as ?triples) where {?s ?p ?o}' http://localhost:9999/sparql
```