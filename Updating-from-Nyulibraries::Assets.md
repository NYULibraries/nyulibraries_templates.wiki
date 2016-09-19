1. Remove `nyulibraries-assets` gem and add new gems to your Gemfile:

 ```
 gem 'nyulibraries_stylesheets', github: 'NYULibraries/nyulibraries_stylesheets'
 gem 'nyulibraries_templates', github: 'NYULibraries/nyulibraries_templates', branch: 'feature/better_testing'
 gem 'nyulibraries_institutions', github: 'NYULibraries/nyulibraries_institutions', branch: 'feature/improve_tests'
 gem 'nyulibraries_javascripts', github: 'NYULibraries/nyulibraries_javascripts'
 ```

2. Since mustache was removed in favor of ERB, convert any layout files in app/views to helper files in app/helpers. You can usually copy the methods directly into a helper.

3. Namespace all required javascripts, stylesheets, and explicitly-rendered views under their respective gems: `nyulibraries_javascripts`, `nyulibraries_stylesheets`, and `nyulibraries_templates`. If integration tests exist on the client project, you can run these to identify assets not found without these namespaces.

 For example, in javascripts the following:
 ```
 //= require nyulibraries
 ```
 becomes:
 ```
 //= require nyulibraries_javascripts/nyulibraries
 ```

 In SCSS the following:
 ```
 @import "nyulibraries";
 ```
 becomes:
 ```
 @import "nyulibraries_stylesheets/nyulibraries";
 ```

1. Replace any references to the helper method `views` with `institution_views`.

1. The helper method `page_entries_info_sunspot` was removed and copied into the only known repo that uses it: [privileges](https://github.com/NYULibraries/privileges/blob/f47df8d34b4629e965e3dad589e7dce766613f83/app/helpers/pagination_helper.rb). Check that this method isn't used.

1. Since the JQuery UI CSS dependency was removed, check that it's not used in the client project by searching for `"ui-"`.

1. Since FontAwesome dependency was removed, check that it's not used in the client project by searching for `"fa-"`.

1. Add the following to your `.gitignore` for Compass integration in nyulibraries_institutions:

 ```
 app/assets/images/nyulibraries_stylesheets/icons-*.png
 ```