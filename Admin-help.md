While the JSON Schemas are still in development we need to update them upon every change. 

1. To update the JSON Schemas in the database run the `bin/update_json_schemas` helper script:
   ```bash
   bin/update_json_schemas /Users/max/.ssh/id_rsa config/authorized_keys/ce_registry/max.pem http://lr-staging.learningtapestry.com
   ```
   for this your public key has to be part of the `config/authorized_keys/`
1. To update the JSON Schema files run:
   ```bash
   curl -s 'http://credreg.net/ctdl/schema/validation/Credential/json?asGroup=true' | jq '.' > fixtures/schemas/credential.json.erb
   curl -s 'http://credreg.net/ctdl/schema/validation/AssessmentProfile/json?asGroup=true' | jq '.' > fixtures/schemas/assessment_profile.json.erb
   curl -s 'http://credreg.net/ctdl/schema/validation/LearningOpportunityProfile/json?asGroup=true' | jq '.' > fixtures/schemas/learning_opportunity_profile.json.erb
   curl -s 'http://credreg.net/ctdl/schema/validation/Agent/json?asGroup=true' | jq '.' > fixtures/schemas/organization.json.erb
   ```
   Note that we use [`jq`](https://stedolan.github.io/jq/) to format the JSON in this example.