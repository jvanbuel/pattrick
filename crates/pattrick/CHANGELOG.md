# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.8.2](https://github.com/jvanbuel/pattrick/compare/pattrick-v0.8.1...pattrick-v0.8.2) - 2026-12-23

### Added

- *(cli)* publish to PyPI

## [0.8.1](https://github.com/jvanbuel/pattrick/compare/pattrick-v0.8.0...pattrick-v0.8.1) - 2026-12-23

### Fixed

- show `az login` prompts so login works in remote IDEs

### Other

- drop homepage, it duplicates repository

## [0.8.0](https://github.com/jvanbuel/pattrick/compare/pattrick-v0.7.0...pattrick-v0.8.0) - 2026-12-21

### Other

- [**breaking**] split into pattrick lib and pattrick-cli crates, release with release-plz and dist
- replace PNG logo with SVG

## 0.7.0 (2026-05-06)

### Bug Fixes

 - <csr-id-1acf70ab37c12379fb2c70b61fba52087c05d4fc/> skip Azure auth for pattrick update
   The `update` command was blocked behind an unconditional call to
   `get_ad_token_for_devops` at the top of `main`, so running
   `sudo pattrick update` would fall back to an interactive `az login`
   when root didn't have cached Azure CLI creds. The GitHub release
   check also ran as a method on `PatTokenManager` despite only hitting
   a public API.
   
   Handle `Update` before constructing `PatTokenManager`, and expose
   `get_latest_version` as a free function that doesn't require auth.
   Also tweak the README to recommend installing to `~/.local/bin` so
   `pattrick update` can write to a user-owned path without sudo.

### Style

 - <csr-id-747d8b11469ed6c75c47d4b8903cf97fb75f8bda/> apply rustfmt and clippy --fix
   Runs `cargo fmt` and `cargo clippy --fix` to clean up import
   ordering and collapse a nested `if let`. No behavior changes.

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 4 commits contributed to the release over the course of 2 calendar days.
 - 21 days passed between releases.
 - 2 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Merge pull request #477 from RobbertDM/main ([`7beb695`](https://github.com/jvanbuel/pattrick/commit/7beb6959928af4392ff5a65d0633ffe44eaba14b))
    - Skip Azure auth for pattrick update ([`1acf70a`](https://github.com/jvanbuel/pattrick/commit/1acf70ab37c12379fb2c70b61fba52087c05d4fc))
    - Apply rustfmt and clippy --fix ([`747d8b1`](https://github.com/jvanbuel/pattrick/commit/747d8b11469ed6c75c47d4b8903cf97fb75f8bda))
    - Updatable dotenv files ([`c2b6820`](https://github.com/jvanbuel/pattrick/commit/c2b68207e1f37c2e1b251fe1e2c2bb432af1d199))
</details>

## 0.6.0 (2026-04-15)

<csr-id-75c2c8f0c5d9dcdc8f5127c25ec637bc82c628bc/>

### Bug Fixes

 - <csr-id-2eeb7dc0e110388bed57adeaa89556b418831d70/> skip Azure auth for pattrick update
   The `update` command was blocked behind an unconditional call to
   `get_ad_token_for_devops` at the top of `main`, so running
   `sudo pattrick update` would fall back to an interactive `az login`
   when root didn't have cached Azure CLI creds. The GitHub release
   check also ran as a method on `PatTokenManager` despite only hitting
   a public API.
   
   Handle `Update` before constructing `PatTokenManager`, and expose
   `get_latest_version` as a free function that doesn't require auth.
   Also tweak the README to recommend installing to `~/.local/bin` so
   `pattrick update` can write to a user-owned path without sudo.

### Style

 - <csr-id-75c2c8f0c5d9dcdc8f5127c25ec637bc82c628bc/> apply rustfmt and clippy --fix
   Runs `cargo fmt` and `cargo clippy --fix` to clean up import
   ordering and collapse a nested `if let`. No behavior changes.

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 4 commits contributed to the release.
 - 1 day passed between releases.
 - 2 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Merge pull request #467 from RobbertDM/fix/update-no-azure-auth ([`1be9eb0`](https://github.com/jvanbuel/pattrick/commit/1be9eb047d5c99bc190862afb04732ad0e68c65f))
    - Merge pull request #466 from RobbertDM/style/fmt-clippy ([`c2b4989`](https://github.com/jvanbuel/pattrick/commit/c2b49892e06f129afc2260a4a2374045def9eff6))
    - Skip Azure auth for pattrick update ([`2eeb7dc`](https://github.com/jvanbuel/pattrick/commit/2eeb7dc0e110388bed57adeaa89556b418831d70))
    - Apply rustfmt and clippy --fix ([`75c2c8f`](https://github.com/jvanbuel/pattrick/commit/75c2c8f0c5d9dcdc8f5127c25ec637bc82c628bc))
</details>

## 0.5.0 (2026-04-14)

<csr-id-75c2c8f0c5d9dcdc8f5127c25ec637bc82c628bc/>

### Style

 - <csr-id-75c2c8f0c5d9dcdc8f5127c25ec637bc82c628bc/> apply rustfmt and clippy --fix
   Runs `cargo fmt` and `cargo clippy --fix` to clean up import
   ordering and collapse a nested `if let`. No behavior changes.

### Bug Fixes

 - <csr-id-2eeb7dc0e110388bed57adeaa89556b418831d70/> skip Azure auth for pattrick update
   The `update` command was blocked behind an unconditional call to
   `get_ad_token_for_devops` at the top of `main`, so running
   `sudo pattrick update` would fall back to an interactive `az login`
   when root didn't have cached Azure CLI creds. The GitHub release
   check also ran as a method on `PatTokenManager` despite only hitting
   a public API.
   
   Handle `Update` before constructing `PatTokenManager`, and expose
   `get_latest_version` as a free function that doesn't require auth.
   Also tweak the README to recommend installing to `~/.local/bin` so
   `pattrick update` can write to a user-owned path without sudo.

### New Features

 - Introduce json and token output formats
 - Always print token if available

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 3 commits contributed to the release over the course of 4 calendar days.
 - 0 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Merge pull request #459 from RobbertDM/main ([`af13929`](https://github.com/jvanbuel/pattrick/commit/af13929bdc5978fc9b2a2fc96045538eaaf2a374))
    - Always print token if available ([`4b28526`](https://github.com/jvanbuel/pattrick/commit/4b2852656ee3d8ac989f9369fc3fc37e743a4c17))
    - Introduce json and token output formats ([`0996dfc`](https://github.com/jvanbuel/pattrick/commit/0996dfc204de33512ffa9948ce96087e0abf352c))
</details>

## 0.4.0 (2025-11-20)

### New Features

 - <csr-id-530a4fe5410122a7d55207f1bf7d0cba53e66bfa/> add new token scopes

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 2 commits contributed to the release.
 - 1 day passed between releases.
 - 1 commit was understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Merge pull request #415 from jvanbuel/push-okznrklozsrw ([`5f323bb`](https://github.com/jvanbuel/pattrick/commit/5f323bb20a0896fee35ed06595314c941c1ff3ba))
    - Add new token scopes ([`530a4fe`](https://github.com/jvanbuel/pattrick/commit/530a4fe5410122a7d55207f1bf7d0cba53e66bfa))
</details>

## 0.3.8 (2025-11-18)

### Bug Fixes

 - <csr-id-f8c6424f9df1ea3624410a57db1836292308bf67/> remove hardcoded organization

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 13 commits contributed to the release over the course of 680 calendar days.
 - 706 days passed between releases.
 - 1 commit was understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Merge pull request #413 from jvanbuel/push-slsnqyupxqvo ([`bf1c210`](https://github.com/jvanbuel/pattrick/commit/bf1c2104bc1fc8db38f5618aefe535f21fc13b09))
    - Remove hardcoded organization ([`f8c6424`](https://github.com/jvanbuel/pattrick/commit/f8c6424f9df1ea3624410a57db1836292308bf67))
    - Update deps ([`b355c08`](https://github.com/jvanbuel/pattrick/commit/b355c0890b19908936a9175847cd9d31214a4f66))
    - Merge pull request #362 from jvanbuel/dependabot/cargo/azure_core-0.25.0 ([`5098251`](https://github.com/jvanbuel/pattrick/commit/50982515a6fa7da11e824992b23bc8a2b93316ac))
    - Update deps ([`9bae981`](https://github.com/jvanbuel/pattrick/commit/9bae9818f884244c092e9c58533950785b4aee01))
    - Update dependencies ([`7387be1`](https://github.com/jvanbuel/pattrick/commit/7387be1607ea0b397ad607ddd60bf4134950cc77))
    - Merge pull request #289 from jvanbuel/dependabot/cargo/tabled-0.17.0 ([`4c7b2df`](https://github.com/jvanbuel/pattrick/commit/4c7b2df49ac4a3207a490b20632c3a70c17e944c))
    - Fix breaking change tabled ([`9ec1e62`](https://github.com/jvanbuel/pattrick/commit/9ec1e62c376092980ebb6003f70065ae365c586b))
    - Maintenance ([`c4c4243`](https://github.com/jvanbuel/pattrick/commit/c4c424370450213fa1a5d329f64d502607fe8ec1))
    - Update azure dependencies ([`5f8ca9a`](https://github.com/jvanbuel/pattrick/commit/5f8ca9a3e72436b101349f37031857370143ef8b))
    - Update petname to v2.0 ([`f25ba4b`](https://github.com/jvanbuel/pattrick/commit/f25ba4b1863ceb540b04ea96f1b8625921c2c091))
    - Fix breaking changes ([`4239dff`](https://github.com/jvanbuel/pattrick/commit/4239dff1596ac057f597456167c8afd2dcf37230))
    - Update dependencies ([`67b4347`](https://github.com/jvanbuel/pattrick/commit/67b43479af2a2022a28ffa247665afde311dd86d))
</details>

## 0.3.7 (2023-12-13)

<csr-id-ffaeac79fe101ea4d01550b94699c484f4acfe5e/>
<csr-id-afc3f155c0ba06ab58eccd84693677aa4e3f3ca3/>

### Chore

 - <csr-id-ffaeac79fe101ea4d01550b94699c484f4acfe5e/> update azure dependencies

### New Features

 - <csr-id-00d9c7d3b98a2734f3f50f00c6b89300d29a8496/> update tabled to 0.11.1

### Bug Fixes

 - <csr-id-845ab8a3ad4f6d1430ffa256e6200222689cc4a0/> broken scope azure credential

### Other

 - <csr-id-afc3f155c0ba06ab58eccd84693677aa4e3f3ca3/> broken az login

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 9 commits contributed to the release.
 - 4 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Merge pull request #136 from jvanbuel/feat/helpful-devops-login-error-message ([`fd078bc`](https://github.com/jvanbuel/pattrick/commit/fd078bc6f92cd363fca97fcbf4839cdbae012540))
    - Add helpful devops help message ([`85e0310`](https://github.com/jvanbuel/pattrick/commit/85e03102382866d1ae29899b086a4d97a751c669))
    - Merge pull request #135 from jvanbuel/to-fix-broken-az-login ([`04c1247`](https://github.com/jvanbuel/pattrick/commit/04c124784befdc533f9c9fef7eaa68184da8781d))
    - Broken scope azure credential ([`845ab8a`](https://github.com/jvanbuel/pattrick/commit/845ab8a3ad4f6d1430ffa256e6200222689cc4a0))
    - Broken az login ([`afc3f15`](https://github.com/jvanbuel/pattrick/commit/afc3f155c0ba06ab58eccd84693677aa4e3f3ca3))
    - Update azure dependencies ([`ffaeac7`](https://github.com/jvanbuel/pattrick/commit/ffaeac79fe101ea4d01550b94699c484f4acfe5e))
    - Merge pull request #49 from oliverw1/patch-1 ([`4a54c85`](https://github.com/jvanbuel/pattrick/commit/4a54c8593fc7a316cbc68a7bc8d5bfb62ae7bf41))
    - Add newline to .env so it becomes a "real" file ([`536b4b8`](https://github.com/jvanbuel/pattrick/commit/536b4b857b5aa13d9066ec679eb03a3e31d90b80))
    - Update tabled to 0.11.1 ([`00d9c7d`](https://github.com/jvanbuel/pattrick/commit/00d9c7d3b98a2734f3f50f00c6b89300d29a8496))
</details>

## 0.3.6 (2023-03-30)

### Bug Fixes

 - <csr-id-1359386c361c4a2f118ebe5b25ffe051291a4f7b/> breaking tests
 - <csr-id-efe490c28d5c70fb4a921ea6469af9a0dc0b9321/> breaking changes azure_identity

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 4 commits contributed to the release.
 - 2 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Breaking tests ([`1359386`](https://github.com/jvanbuel/pattrick/commit/1359386c361c4a2f118ebe5b25ffe051291a4f7b))
    - Breaking changes azure_identity ([`efe490c`](https://github.com/jvanbuel/pattrick/commit/efe490c28d5c70fb4a921ea6469af9a0dc0b9321))
    - Merge pull request #2 from jvanbuel/fix-pattrick-create-stdout ([`8222027`](https://github.com/jvanbuel/pattrick/commit/8222027a91936443ce1d8c1b394a7038e581a55d))
    - Only print token to std-out when creating tokens ([`4ddabab`](https://github.com/jvanbuel/pattrick/commit/4ddabab7e0fd2b4ed59a03d183c92a95a0b5e331))
</details>

## 0.3.5 (2023-01-05)

<csr-id-c073406a43f93aa2b55da285867283a9ad28bcae/>

### Other

 - <csr-id-c073406a43f93aa2b55da285867283a9ad28bcae/> don't request ad token for version command

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 1 commit contributed to the release.
 - 2 days passed between releases.
 - 1 commit was understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Don't request ad token for version command ([`c073406`](https://github.com/jvanbuel/pattrick/commit/c073406a43f93aa2b55da285867283a9ad28bcae))
</details>

## 0.3.4 (2023-01-03)

### Bug Fixes

 - <csr-id-3519844591a06c19ac9bf89aad648d8e6979ce88/> add tokio_test blocking thread for async doc examples
 - <csr-id-f533d43867a8446ed5a48ec756791e59f03bee31/> remove trailing and leading quotes of scopes

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 3 commits contributed to the release over the course of 1 calendar day.
 - 1 day passed between releases.
 - 2 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Add tokio_test blocking thread for async doc examples ([`3519844`](https://github.com/jvanbuel/pattrick/commit/3519844591a06c19ac9bf89aad648d8e6979ce88))
    - Remove trailing and leading quotes of scopes ([`f533d43`](https://github.com/jvanbuel/pattrick/commit/f533d43867a8446ed5a48ec756791e59f03bee31))
    - Remove rustdoc missing doc code feature ([`4e41d62`](https://github.com/jvanbuel/pattrick/commit/4e41d623b41c22389fcf6c921b03b3c8f29e494e))
</details>

## 0.3.3 (2023-01-02)

<csr-id-8eb0b74ed838649f33f793012d20afe4d9ea9cf5/>

### New Features

 - <csr-id-74e3abd79cf3031f17fce0679bea6711f8dc9ee1/> use version of the implementation crate instead of clap crate

### Other

 - <csr-id-8eb0b74ed838649f33f793012d20afe4d9ea9cf5/> activate tar feature flags self_update

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 2 commits contributed to the release.
 - 1 day passed between releases.
 - 2 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Use version of the implementation crate instead of clap crate ([`74e3abd`](https://github.com/jvanbuel/pattrick/commit/74e3abd79cf3031f17fce0679bea6711f8dc9ee1))
    - Activate tar feature flags self_update ([`8eb0b74`](https://github.com/jvanbuel/pattrick/commit/8eb0b74ed838649f33f793012d20afe4d9ea9cf5))
</details>

## 0.3.2 (2022-12-31)

### Bug Fixes

- Change output destination of fig autocomplete generation script to target directory

## 0.3.1 (2022-12-31)

### New Features

- add documentation and small refactorings to improve UX

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 1 commit contributed to the release.
 - 0 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Add documentation and small refactorings to improve UX ([`6be2336`](https://github.com/jvanbuel/pattrick/commit/6be23367f377a2a7f4b07bfc04773895ff242a35))
</details>

## 0.3.0 (2022-12-30)

### New Features

 - <csr-id-b202c5ab3445cd9b73b253e3e1915e51a33b9c07/> use enums for token scope
 - <csr-id-641778af1a55c4552a00dc27ec49a7188a509c02/> possibility of removal by name instead of id
- support multiple scopes for PAT creation
- add logging
- add azure auto-login if no credentials are found

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 13 commits contributed to the release over the course of 2 calendar days.
 - 2 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Support multiple scopes for PAT creation ([`1db6804`](https://github.com/jvanbuel/pattrick/commit/1db6804a5b6259c553a17bf18142271b476b14e8))
    - Rename github.rs to release.rs ([`bbbdc86`](https://github.com/jvanbuel/pattrick/commit/bbbdc86793631d60d51abacf0d3d7e9d23017a2b))
    - Add tests for custom deserializer ([`3132980`](https://github.com/jvanbuel/pattrick/commit/3132980b8227c5d424073b95a820e47bc97f4f11))
    - Add logging ([`13d2d91`](https://github.com/jvanbuel/pattrick/commit/13d2d91df5b061b2924595729fe3deeb2ba02d46))
    - Refactor crud ([`c805e18`](https://github.com/jvanbuel/pattrick/commit/c805e1880184e901efede1a9b9d7705bc17bbb0c))
    - Custom deserialization for scopes ([`9559315`](https://github.com/jvanbuel/pattrick/commit/955931562233ce9055546da2f799fac1c1cdd13a))
    - Refactor ([`f32690e`](https://github.com/jvanbuel/pattrick/commit/f32690e59c380015c3374a41df099d216cadcdd7))
    - Use enums for token scope ([`b202c5a`](https://github.com/jvanbuel/pattrick/commit/b202c5ab3445cd9b73b253e3e1915e51a33b9c07))
    - Possibility of removal by name instead of id ([`641778a`](https://github.com/jvanbuel/pattrick/commit/641778af1a55c4552a00dc27ec49a7188a509c02))
    - Implement paging for list operation ([`5c5fba1`](https://github.com/jvanbuel/pattrick/commit/5c5fba1a37c99d3710048a215afc230b1173780e))
    - Remove emoji dependency ([`89a3095`](https://github.com/jvanbuel/pattrick/commit/89a309599fa99daad75aff2da07a15ac235f35c1))
    - Add azure auto-login if now credentials are found ([`aa40f7a`](https://github.com/jvanbuel/pattrick/commit/aa40f7a61b21b76b756b3d34f79503011bf1c157))
    - Save progress ([`dea5ce2`](https://github.com/jvanbuel/pattrick/commit/dea5ce23c62cdd896ccd8379b437e7b9a31a5196))
</details>

## v0.2.0 (2022-10-27)

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 4 commits contributed to the release.
 - 16 days passed between releases.
 - 0 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Add multiple targets in makefile ([`2547137`](https://github.com/jvanbuel/pattrick/commit/2547137fca770387cd6c5f63cf52ab2472cf4a50))
    - Split clap cli into different crate for fig spec generation ([`949f90b`](https://github.com/jvanbuel/pattrick/commit/949f90ba77014dde215cda1d90a283e73aa25c85))
    - Fix bug with write offset ([`f97a746`](https://github.com/jvanbuel/pattrick/commit/f97a746cd1233b0e28118528ab5722af6cd932a2))
    - Create .netrc if it does not exist ([`69da6d3`](https://github.com/jvanbuel/pattrick/commit/69da6d3dc917b5717d01a508a654f00deba056fa))
</details>

## v0.1.0 (2022-10-10)

### Commit Statistics

<csr-read-only-do-not-edit/>

 - 12 commits contributed to the release over the course of 6 calendar days.
 - 0 commits were understood as [conventional](https://www.conventionalcommits.org).
 - 0 issues like '(#ID)' were seen in commit messages

### Commit Details

<csr-read-only-do-not-edit/>

<details><summary>view details</summary>

 * **Uncategorized**
    - Split between lib and cli ([`adceb87`](https://github.com/jvanbuel/pattrick/commit/adceb8755a7249ad2a4528709bf2190ffafaae0d))
    - Support for .netrc file ([`ef9805b`](https://github.com/jvanbuel/pattrick/commit/ef9805b3c0bc2987e5328a148ad1c7a8b73f1915))
    - Support for .env file ([`0c26794`](https://github.com/jvanbuel/pattrick/commit/0c26794c36dd58822c01f7cdfac7f1dca41033f9))
    - Use chrono for timestamp ([`4fd6eef`](https://github.com/jvanbuel/pattrick/commit/4fd6eefcf05b2553c4da194f4aa4b5fc778778f3))
    - Basic functionality done ([`61d0fb0`](https://github.com/jvanbuel/pattrick/commit/61d0fb079df80f0946ac92462977c967bfa301c0))
    - Experiment with tabled ([`4291de0`](https://github.com/jvanbuel/pattrick/commit/4291de0531ad8631a7b7d3f8e1b78abaf32274f1))
    - Progress on list ([`c8cdb95`](https://github.com/jvanbuel/pattrick/commit/c8cdb95866aeca8dcbc9eee75f6338ad355345d9))
    - Progress ([`fcf43d5`](https://github.com/jvanbuel/pattrick/commit/fcf43d5e48413e86749cd26da1ee8c24db06c8a1))
    - Refactor ([`d552012`](https://github.com/jvanbuel/pattrick/commit/d55201208f99be5d4291cfeeb1355bed519c888e))
    - Expand clap commands ([`308b365`](https://github.com/jvanbuel/pattrick/commit/308b365a7a65d0c7b6b60ec999f4e92bb0bed742))
    - Add clap config ([`9b30edd`](https://github.com/jvanbuel/pattrick/commit/9b30edd16b5462796b104ea268f6f91b4b909a3c))
    - Initial commit ([`020da8c`](https://github.com/jvanbuel/pattrick/commit/020da8c903a221c7d27886684a6c147485f9716a))
</details>

