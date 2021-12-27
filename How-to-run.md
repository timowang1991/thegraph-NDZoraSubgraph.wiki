# Create a subgraph on TheGraph studio
* go to https://thegraph.com/studio/subgraph to create one

# Commands
* enter container
```
docker exec -it zora-rinkeby sh
```

* edit `schema.graphql`

* gen code
```
npx graph codegen
```

* authenticate studio with deploy key
```
npx graph auth --studio
```

* deploy
```
npx graph deploy --studio ndzorasubgraph
```