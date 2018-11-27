```
ssh -i ~/.ssh/rialto.pem -L 9999:rialto-dev.clqwjadk8neo.us-west-2.neptune.amazonaws.com:8182 -N ec2-user@<bastion host>
```

```
echo 'select ?s ?p ?o where {?s ?p ?o} limit 10' > ten-triples.sparql
curl --data-urlencode query@ten-triples.sparql http://localhost:9999/sparql
```

Count of the triples:
```
echo 'select (COUNT(?s) as ?triples) where {?s ?p ?o}' > count-all.sparql
curl --data-urlencode query@count-all.sparql http://localhost:9999/sparql
```