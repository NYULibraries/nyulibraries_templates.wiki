1. Remove `nyulibraries-assets` gem and add new gems to your Gemfile:

```
gem 'nyulibraries_stylesheets', github: 'NYULibraries/nyulibraries_stylesheets'
gem 'nyulibraries_templates', github: 'NYULibraries/nyulibraries_templates', branch: 'feature/better_testing'
gem 'nyulibraries_institutions', github: 'NYULibraries/nyulibraries_institutions', branch: 'feature/improve_tests'
gem 'nyulibraries_javascripts', github: 'NYULibraries/nyulibraries_javascripts'
```