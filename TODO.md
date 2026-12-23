# TODO

- Run the use case live: deploy it with "Deploy AAP UseCases", run
  the workflow "Deploy TRA" for each flavour, then `tests/check-deployed-tra.yml`.
  Confirm that both setup nodes run in parallel and get `tra_vm_name`. Run
  each setup job twice to confirm no changes on the repeat. Test "Retire TRA".
- The AutoDeploy catalog needs the GitHub read token
  `vaulted_github_token_ai_dev_environment_secrets` (user input) before the
  use case can be deployed.
