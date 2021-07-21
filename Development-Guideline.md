Welcome to the castcle-api wiki!
## NPX useful command
Create library. \
`npx nx g @nrwl/workspace:lib $name`. \

Run all test. \
`npx nx run-many --all --target=test`. \
Rename library. \
`npx nx g @nrwl/workspace:move --project $from $to`. \
Run multiple apps (up to 3 apps). \
`npx nx run-many --target=serve --projects=authentications,feeds,metadata,notifications --parallel`. 