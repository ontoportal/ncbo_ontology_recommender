ncbo_ontology_recommender 
=========================

## Running tests

Tests run against Docker backends managed by [ontoportal_testkit](https://github.com/ontoportal/ontoportal_testkit), with mgrep as a dependency service. Backends: `fs` (4store), `ag` (AllegroGraph), `vo` (Virtuoso), `gd` (GraphDB).

```bash
bundle exec rake test:docker:fs              # host Ruby, backends in Docker
bundle exec rake test:docker:fs:container    # all in a Linux container, as CI does
bundle exec rake "test:docker:up[fs]"        # backends only, for local development
bundle exec rake "test:docker:down[fs]"
```
