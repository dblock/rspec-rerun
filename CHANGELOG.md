# Changelog

## 1.2.1 (Next)

* [#60](https://github.com/dblock/rspec-rerun/pull/60): Pin GitHub Actions to commit SHAs, and have Dependabot update ruby-gem-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* [#60](https://github.com/dblock/rspec-rerun/pull/60): Upgrade ruby-gem-release to 0.12.0 - [@dblock](https://github.com/dblock).
* Your contribution here.

## 1.2.0 (2026/11/25)

* [#53](https://github.com/dblock/rspec-rerun/pull/53): Replace Travis CI with GitHub Actions, test on Ruby 2.7 through 4.0 and JRuby, and upgrade RuboCop to 1.92 - [@dblock](https://github.com/dblock).
* [#54](https://github.com/dblock/rspec-rerun/pull/54): Lint Markdown, YAML, and spelling with rubocop-md, rubocop-prose, rubocop-spellcheck, and rubocop-yaml in a separate Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#55](https://github.com/dblock/rspec-rerun/pull/55): Run CI pushes only on the default branch, cancel superseded pull request runs, skip duplicate lint in the test matrix, and bound job times - [@dblock](https://github.com/dblock).
* [#57](https://github.com/dblock/rspec-rerun/pull/57): Release with ruby-gem-release through a manually dispatched GitHub Actions workflow and RubyGems Trusted Publishing - [@dblock](https://github.com/dblock).
* [#58](https://github.com/dblock/rspec-rerun/pull/58): Register the rerun formatter without `--format`, so formatters in `SPEC_OPTS` and a `default_formatter` set in `RSpec.configure` keep working - [@dblock](https://github.com/dblock).
* [#59](https://github.com/dblock/rspec-rerun/pull/59): Fail with an explanation instead of `Errno::ENOENT` when RSpec fails without recording failed examples, such as on a load error or a SimpleCov minimum coverage check - [@dblock](https://github.com/dblock).

## 1.1.0 (7/02/2015)

* Test against multiple RSpec 3 versions - [@dblock](https://github.com/dblock).
* [#46](https://github.com/dblock/rspec-rerun/pull/46): remove rspec-legacy_formatters to fix output with rspec-core 3.3 - [@thekendalmiller](https://github.com/thekendalmiller).
* [#44](https://github.com/dblock/rspec-rerun/pull/44): support RSpec > 3.0 and shared example group - [@thekendalmiller](https://github.com/thekendalmiller).

## 1.0.0 (5/13/2015)

* [#34](https://github.com/dblock/rspec-rerun/pull/37): Move formatter into rspec-rerun/formatter and make tasks explicitly required - [@grosser](https://github.com/grosser).
* [#33](https://github.com/dblock/rspec-rerun/pull/33): Only support RSpec 3 - [@grosser](https://github.com/grosser).

## 0.3.1 (5/12/2015)

* [#30](https://github.com/dblock/rspec-rerun/pull/30): Fixed RSPEC_RERUN_TAG option issue - [@kinopyo](https://github.com/kinopyo).

## 0.3.0 (3/10/2015)

* [#22](https://github.com/dblock/rspec-rerun/pull/22): Added support for RSpec 3 - [@nightscape](https://github.com/nightscape), [@dblock](https://github.com/dblock).
* [#23](https://github.com/dblock/rspec-rerun/issues/23): Fixed dual formatter error - [@KurtPreston](https://github.com/KurtPreston).
* [#26](https://github.com/dblock/rspec-rerun/pull/26): Allow disabling RSpec verbose output - [@KurtPreston](https://github.com/KurtPreston).
* [#26](https://github.com/dblock/rspec-rerun/pull/26): Added support for running on a specific tag - [@KurtPreston](https://github.com/KurtPreston).

## 0.2.0

* [#20](https://github.com/dblock/rspec-rerun/pull/20): Added support for ~/.rspec - [@grosser](https://github.com/grosser).
* [#14](https://github.com/dblock/rspec-rerun/issues/14), [#2](https://github.com/dblock/rspec-rerun/issues/2), [#19](https://github.com/dblock/rspec-rerun/pull/19): Additionally use progress or other formatter specified in .rspec - [@grosser](https://github.com/grosser).
* [#12](https://github.com/dblock/rspec-rerun/issues/12): Fixing execution of tests without names - [@KurtPreston](https://github.com/KurtPreston).
* Removed Jeweler and rewritten rspec-rerun.gemspec - [@dblock](https://github.com/dblock).
* Added RuboCop, Ruby-style linter - [@dblock](https://github.com/dblock).

## 0.1.3

* [#10](https://github.com/dblock/rspec-rerun/pull/10): Add optional `retry_count` argument to `rspec-rerun:spec` - [@mzikherman](https://github.com/mzikherman), [@dblock](https://github.com/dblock).
* Added support for `RSPEC_RERUN_RETRY_COUNT` and `RSPEC_RERUN_PATTERN` environment variables - [@dblock](https://github.com/dblock).
* Report failed count and log rake task retry messages to `$stderr` - [@dblock](https://github.com/dblock).

## 0.1.2

* Fix failed `rake rspec-rerun:rerun` being falsely reported as success - [@jonleighton](https://github.com/jonleighton).
* [#9](https://github.com/dblock/rspec-rerun/pull/9): Added test for the `rspec-rerun:spec` Rake task - [@errm](https://github.com/errm).

## 0.1.1

* Added logo - [@dblock](https://github.com/dblock).
* [#1](https://github.com/dblock/rspec-rerun/issues/1): Require `rspec/core/rake_task` explicitly in `rspec.rake` - [@dblock](https://github.com/dblock), [@TylerRick](https://github.com/TylerRick).

## 0.1.0

* Initial public release, including `RSpec::Rerun::Formatters::FailuresFormatter` and the `rspec-rerun:run`, `rspec-rerun:rerun`, and `rspec-rerun:spec` Rake tasks - [@dblock](https://github.com/dblock).
