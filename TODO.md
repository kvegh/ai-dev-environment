# TODO

- Run the use case live: deploy it with "Deploy AAP UseCases", run
  "Deploy TRA" for each flavour, then `tests/check-deployed-tra.yml`. Run
  each setup job twice to confirm no changes on the repeat. Test "Retire TRA".
- Git identity for the `aiops` flavour: no keypair `tra-aiops` exists. The
  user decides whether to create one; then deliver its public key to the
  user for registration. Until then the aiops TRA gets no checkouts.
- The AutoDeploy catalog needs the GitHub read token
  `vaulted_github_token_ai_dev_environment_secrets` (user input) before the
  use case can be deployed.
