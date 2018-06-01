Generate a new API:

java -jar swagger-codegen-cli-2.3.1.jar generate -i ./swagger.json -l php -o looker_sdk  --git-user-id dlc-solutions --git-repo-id lookerphp --api-package Looker\\Api --model-package Looker\\Model