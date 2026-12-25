# Changelog

## [0.8.0](https://github.com/h-michael/kabu/compare/v0.7.1..v0.8.0) - 2026-12-25


- **fix**: Remove Windows-only code unreachable outside tests - ([e02bfa0](https://github.com/h-michael/kabu/commit/e02bfa0b499bb57ad94408e2921ef888be7b39d2))
- **feat**(link): Add exclude patterns for glob link entries - ([f78a548](https://github.com/h-michael/kabu/commit/f78a548d54ce311a384281d6ea4216f148f9e6dc))
- **docs**(examples): Link .claude selectively, copy CLAUDE.md/rules - ([270d1df](https://github.com/h-michael/kabu/commit/270d1df28d3b7d9a78a5ac26874ec71d33c4c942))
- **fix**: Refuse writes that escape the worktree via a symlink - ([76ca625](https://github.com/h-michael/kabu/commit/76ca62590e1f17de4d2a2e3bf43a18e226f3e4b8))
- **fix**: Only flag a symlinked ancestor as escaping the worktree - ([3cb794c](https://github.com/h-michael/kabu/commit/3cb794c87549bc0481ba9c4988537b63bf7327c9))
- **feat**: Allow on_conflict to vary by conflict kind - ([8f96f2a](https://github.com/h-michael/kabu/commit/8f96f2a23517bb6a7d0e2b7447a620c5e061c826))
- **feat**: Add setup subcommand to re-run mkdir/link/copy - ([9b46fa7](https://github.com/h-michael/kabu/commit/9b46fa7e52eac9cf2fbf9ab239d19392c8efab0c))
- **feat**: Summarize clean link/copy operations per config entry - ([76bd920](https://github.com/h-michael/kabu/commit/76bd920ca1ad596555271aab7937598d09bfcc38))
- **fix**: State that no worktree was created on untrusted-hooks abort - ([03b5e5c](https://github.com/h-michael/kabu/commit/03b5e5cd22e40a4a6cb071805ccd908329767fcd))
- **fix**: Make kabu setup idempotent and dry-run non-destructive - ([380c749](https://github.com/h-michael/kabu/commit/380c7493d33d114039c8ab8fe3c566d8d2fde50a))
- **fix**: Report already-linked targets in dry-run too - ([01957c8](https://github.com/h-michael/kabu/commit/01957c85d02c93def42e25620c023b674252abee))
- **feat**: Treat a copy target with matching content as up to date - ([00df862](https://github.com/h-michael/kabu/commit/00df862cb694c8d8c8ec60ef2f8ca4dc8d38c23c))
- **chore**(ci): Bump docker/setup-buildx-action from 4.2.0 to 4.3.0 - ([9966aa0](https://github.com/h-michael/kabu/commit/9966aa07e3539946a4da822075cc1902937f04e0))
- **chore**(ci): Bump softprops/action-gh-release from 3.0.2 to 3.0.3 - ([8de1026](https://github.com/h-michael/kabu/commit/8de1026be3601db2347e107fe8f7fb717f38e92e))
- **chore**(ci): Bump orhun/git-cliff-action from 4.8.0 to 4.9.0 - ([85dc9ce](https://github.com/h-michael/kabu/commit/85dc9ce8879d69afd0839ad3ef1e442e53006fa1))
- **chore**(deny): Ignore unsafe-libyaml advisory - ([3493679](https://github.com/h-michael/kabu/commit/3493679fc2a8677b7a5acab27a53f2cd5490fa99))
- **fix**(add): Resolve path_template against repo root - ([d7b7dc0](https://github.com/h-michael/kabu/commit/d7b7dc0954e635518e9e639f07f8d82f206b890b))
- **chore**(ci): Bump orhun/git-cliff-action from 4.9.0 to 4.9.1 - ([eb1390d](https://github.com/h-michael/kabu/commit/eb1390d488b2a89c24a7db51dae9abffc9030a07))
- **chore**(ci): Bump docker/setup-buildx-action from 4.3.0 to 4.4.1 - ([ee252e0](https://github.com/h-michael/kabu/commit/ee252e03a43487e41fee5a5d8590f23a83d5f7f6))
- **fix**: Use exact tmux target in config template - ([0a39348](https://github.com/h-michael/kabu/commit/0a393484b04ef83733788bda86bad8e17e3592c6))
- **chore**(ci): Bump rust-lang/crates-io-auth-action from 1.0.5 to 1.0.6 - ([33c6a82](https://github.com/h-michael/kabu/commit/33c6a820b7e1ac4eed7ff724911c4e59e9e83576))
- **fix**: Simplify trust path check for needless_bool - ([e1070fb](https://github.com/h-michael/kabu/commit/e1070fbe370b1afe5e31c7db5accda5a9fd45c2a))
- **fix**: Replace unmaintained chrono with jiff - ([38f85d1](https://github.com/h-michael/kabu/commit/38f85d16b8bfc0a3bfa49cdfa40b5df585f7543e))
- **chore**(ci): Bump softprops/action-gh-release from 3.0.3 to 3.0.4 - ([c01ed38](https://github.com/h-michael/kabu/commit/c01ed38d98c99320a4a9586c2fbe3060db766de5))
- **chore**(ci): Bump EmbarkStudios/cargo-deny-action from 2.1.1 to 2.1.4 - ([c864361](https://github.com/h-michael/kabu/commit/c864361268d8cdc4359245a2235c607ab11e33cf))
- **fix**(remove): Detect unpushed commits without upstream - ([bde7396](https://github.com/h-michael/kabu/commit/bde73962717d8902ec297119bc054f4202395d4d))
- **chore**(ci): Bump softprops/action-gh-release from 3.0.4 to 3.0.6 - ([fee77ec](https://github.com/h-michael/kabu/commit/fee77ecc6207f9da63394d233a569211bc1de91a))
- **chore**(ci): Bump EmbarkStudios/cargo-deny-action from 2.1.4 to 2.1.5 - ([2b623bd](https://github.com/h-michael/kabu/commit/2b623bd48c2e2d7e2959d9a70297e7bc23521c65))
- **chore**(deps): Bump walkdir from 2.5.1 to 3.1.1 - ([4c97a7c](https://github.com/h-michael/kabu/commit/4c97a7c2d6ee318d3f4c62ab746d3dad935abe61))
- **chore**(ci): Bump softprops/action-gh-release from 3.0.6 to 3.1.0 - ([2d3d71d](https://github.com/h-michael/kabu/commit/2d3d71d1c21a00d5cc6eda60bb4f78a28a5e7934))
## [0.7.1](https://github.com/h-michael/kabu/compare/v0.7.0..v0.7.1) - 2026-07-28


- **chore**(ci): Bump EmbarkStudios/cargo-deny-action from 2.0.17 to 2.0.20 - ([1f800c0](https://github.com/h-michael/kabu/commit/1f800c0ab7fa88034438c306ec028fafcb636b71))
- **chore**(ci): Bump docker/setup-buildx-action from 4.0.0 to 4.1.0 - ([3ea11cd](https://github.com/h-michael/kabu/commit/3ea11cd41a82aa18a4154fa7555586c04b77fdea))
- **chore**(ci): Bump actions/checkout from 6.0.2 to 6.0.3 - ([00bc31a](https://github.com/h-michael/kabu/commit/00bc31a4bb94168ca7c6e674cb30aa9a03d4baf0))
- **chore**(ci): Bump actions/cache from 5.0.5 to 6.0.0 - ([0b89fb4](https://github.com/h-michael/kabu/commit/0b89fb4e4e9b63064be14c30f2bb1c41c77d9823))
- **chore**(ci): Bump softprops/action-gh-release from 3.0.0 to 3.0.1 - ([764e3e0](https://github.com/h-michael/kabu/commit/764e3e0097fb2482fee553b93a63ee8b17c1ce1f))
- **chore**(ci): Bump actions/checkout from 6.0.3 to 7.0.0 - ([f649985](https://github.com/h-michael/kabu/commit/f649985c8986304cf4ba0e2459430c4cc9d489a6))
- **chore**(ci): Bump rust-lang/crates-io-auth-action from 1.0.4 to 1.0.5 - ([8b11697](https://github.com/h-michael/kabu/commit/8b1169754d2a076ff74343671ed7f2132eea0e85))
- **chore**(ci): Bump docker/setup-buildx-action from 4.1.0 to 4.2.0 - ([eaaa003](https://github.com/h-michael/kabu/commit/eaaa003a23bf0865f1112805c5b398d4dba83d52))
- **chore**(ci): Bump actions/cache from 6.0.0 to 6.1.0 - ([ca6826f](https://github.com/h-michael/kabu/commit/ca6826f4a40fdbd59ed5232c7b6bf0f47e8bd3ab))
- **fix**(deps): Update crossbeam-epoch to fix RUSTSEC-2026-0204 - ([eed36b3](https://github.com/h-michael/kabu/commit/eed36b3d19a604c3f304df57b3767ca93a8938a0))
- **fix**(hooks): Load config from main worktree, not current one - ([c5d4af7](https://github.com/h-michael/kabu/commit/c5d4af77423246aca182ce9ed6f197fb05c52091))
- **fix**(hooks): Run post_remove hooks in main worktree - ([1109cb6](https://github.com/h-michael/kabu/commit/1109cb6ccbf7dab0bdffe909732ec3214f942d5d))
- **fix**(hooks): Populate KABU_BRANCH for remove hooks - ([4e17313](https://github.com/h-michael/kabu/commit/4e173132739ff140a8df8d4f848049de0ae0a0d2))
- **chore**(ci): Bump EmbarkStudios/cargo-deny-action from 2.0.20 to 2.1.1 - ([0c861bc](https://github.com/h-michael/kabu/commit/0c861bc83883572ce499f5db024b6ff2e50c74ab))
- **chore**(ci): Bump softprops/action-gh-release from 3.0.1 to 3.0.2 - ([ab10721](https://github.com/h-michael/kabu/commit/ab10721adcff29138258c059458c33bdb4b27a63))
- **chore**(ci): Bump actions/checkout from 7.0.0 to 7.0.1 - ([0bc09f6](https://github.com/h-michael/kabu/commit/0bc09f6ccc769b53e79e5108e7d7ab6c05070e52))
- **fix**(vcs): Make git repository_root resolve the main worktree - ([1b2d556](https://github.com/h-michael/kabu/commit/1b2d55657a6e98c5ae14fcf127c9bb71bf61886d))
- **refactor**(vcs): Rename repository_root to main_workspace_root - ([2738494](https://github.com/h-michael/kabu/commit/27384941b87b2abef21c30d754d8e63d7efc03be))
- **refactor**: Drop redundant main_workspace_path_for calls - ([3628063](https://github.com/h-michael/kabu/commit/36280630dc30725c2519ce1c1dd355a4eb13db00))
- **fix**(trust): Resolve explicit paths to the main worktree - ([97b16eb](https://github.com/h-michael/kabu/commit/97b16eb1ad142ace06a127feae39b5c42e8e5ad0))
## [0.7.0](https://github.com/h-michael/kabu/compare/v0.6.0..v0.7.0) - 2026-05-25


- **feat**: [**breaking**] Add Emacs keybindings to all search fields - ([1ae70ad](https://github.com/h-michael/kabu/commit/1ae70adb4a7fe4708087353b305462d5e76d4bae))
- **fix**(add): Walk only the glob's literal prefix and cache tracked files - ([916afda](https://github.com/h-michael/kabu/commit/916afda03b34875f482400b70d2d2ac1c677b813))
- **chore**(ci): Bump orhun/git-cliff-action from 4.7.1 to 4.8.0 - ([1c34c1f](https://github.com/h-michael/kabu/commit/1c34c1f088a5d6555b6cd5f0aab700398bde2ba1))
- **chore**(ci): Bump softprops/action-gh-release from 2.6.1 to 3.0.0 - ([80b2070](https://github.com/h-michael/kabu/commit/80b2070651524e46aa0d939db71797f894138427))
- **chore**(ci): Bump taiki-e/upload-rust-binary-action from 1.29.1 to 1.30.2 - ([c20793a](https://github.com/h-michael/kabu/commit/c20793ab8fb8cf5093dfa80262cdfc4773d337a5))
- **chore**(ci): Bump actions/cache from 5.0.4 to 5.0.5 - ([882821f](https://github.com/h-michael/kabu/commit/882821fa59b08e8ddf957df746ca8b9cdc3db4e7))
- **chore**(ci): Bump EmbarkStudios/cargo-deny-action from 2.0.15 to 2.0.17 - ([188f55c](https://github.com/h-michael/kabu/commit/188f55c75abf091c2bca98df0a89cc9a4c2e4d53))
## [0.6.0](https://github.com/h-michael/kabu/compare/v0.5.0..v0.6.0) - 2026-04-05


- **feat**: Add rm alias for remove command - ([74fc4f2](https://github.com/h-michael/kabu/commit/74fc4f29c74f4936e53f709f91a90e18ac36ca4b))
- **docs**: Update README.md - ([5c01eed](https://github.com/h-michael/kabu/commit/5c01eed0bbb9a8dbc324c5129f2b63d2bc3e513d))
- **feat**: Improve UI and messages - ([29e0b4d](https://github.com/h-michael/kabu/commit/29e0b4dfd49d5416f79958c1ed2429a3fa9e5854))
- **feat**: Introduce GitHub Actions Cache - ([469eabf](https://github.com/h-michael/kabu/commit/469eabf17d71ff66d910171812435593a78a7e8a))
- **feat**: [**breaking**] Rename config keys for clarity - ([0b14c15](https://github.com/h-michael/kabu/commit/0b14c15f5e6b22edb897f94dc9ab56b5b04580db))
- **fix**: Correctly handle non-origin remote names - ([a4eb4cb](https://github.com/h-michael/kabu/commit/a4eb4cb54783ceb72e7cd6bdb03d4ba5c7e48008))
- **docs**: Enhance CLI help, README, and configuration consistency - ([12e4478](https://github.com/h-michael/kabu/commit/12e4478ff41c071cae2b1dcb046a8ec6faeeced2))
- **feat**: Add shell integration and CD commands with improved trust system - ([c500ca6](https://github.com/h-michael/kabu/commit/c500ca6f87fe77e0571e8097306ffb8af9757ca1))
- **feat**: Implement trust system with full config tracking and diff display - ([e184bd4](https://github.com/h-michael/kabu/commit/e184bd4f2be7d794e3f5f2b27c6e4cb4623e1317))
- **chore**(ci): Bump EmbarkStudios/cargo-deny-action from 2.0.14 to 2.0.15 - ([a040112](https://github.com/h-michael/kabu/commit/a040112edd09f950296a41a5dbb62133bf0258ba))
- **refactor**: Unify dry-run hook output - ([a82aae3](https://github.com/h-michael/kabu/commit/a82aae3e83c66c5459111a10f56d1f72cdc78adb))
- **docs**: Fix config extension wording - ([d974a0f](https://github.com/h-michael/kabu/commit/d974a0fa5957b0a74840cd4e50ddfc88a5ebb683))
- **refactor**: Centralize trust checks and worktree removal - ([7f7e8d7](https://github.com/h-michael/kabu/commit/7f7e8d7029fbe8ab11b50375688e5e8bd24269ec))
- **feat**: Migrate interactive UI to ratatui - ([2decc58](https://github.com/h-michael/kabu/commit/2decc58d5b22eb6bae058c8ce8c4e70591b59b1f))
- **feat**: Add Windows hook shell selection - ([7cb0a40](https://github.com/h-michael/kabu/commit/7cb0a40c7759457fcd13e63de5c698dbb6dd01cd))
- **chore**(ci): Bump actions/checkout from 6.0.1 to 6.0.2 - ([3b5f624](https://github.com/h-michael/kabu/commit/3b5f624b27baa2e4b4e4455ff8bc9422217b3871))
- **chore**(ci): Bump actions/cache from 5.0.1 to 5.0.2 - ([0c1ee44](https://github.com/h-michael/kabu/commit/0c1ee440f968fdd173fd594a9fbc482896dcb3a4))
- **feat**: Add config new and global config - ([0546b56](https://github.com/h-michael/kabu/commit/0546b56b6e5e6dc2d64a47759974c30d352b3b66))
- **refactor**: Move interactive UI logic to submodules - ([2979641](https://github.com/h-michael/kabu/commit/2979641374544c8041e0b0faf3f91b6cf88573ec))
- **feat**: Add auto_cd configuration and rename switch to cd - ([cceff13](https://github.com/h-michael/kabu/commit/cceff135643e17abbafde3a122fbc55dfcd007dd))
- **docs**: Update documentation for auto_cd and config changes - ([e86a667](https://github.com/h-michael/kabu/commit/e86a667ba293ce505aaac66453c00609aa690db6))
- **chore**(ci): Bump docker/setup-buildx-action from 3.0.0 to 3.12.0 - ([5e7499e](https://github.com/h-michael/kabu/commit/5e7499e8b1df96eaabcccdf831630688906fe45c))
- **chore**(ci): Bump actions/cache from 5.0.2 to 5.0.3 - ([20a89fd](https://github.com/h-michael/kabu/commit/20a89fdd0cc93c563674877a02002951dd6258e5))
- **feat**: Add VCS abstraction layer for git/jj support - ([cdccfaa](https://github.com/h-michael/kabu/commit/cdccfaaad5ccfaa1c9e11e93c36b0ce681cfc6e6))
- **feat**: Implement jj workspace provider - ([3c06eb1](https://github.com/h-michael/kabu/commit/3c06eb1b05f5cfa9af98ecd84aaf1a28185f5321))
- **refactor**: Update commands to use VCS provider abstraction - ([b677133](https://github.com/h-michael/kabu/commit/b6771334025a977e8ac24a3e3c9aefa705ec7729))
- **docs**: Update documentation and CLI help for jj support - ([a879f01](https://github.com/h-michael/kabu/commit/a879f017ea6175d333f5104da92d48149d6b2eab))
- **refactor**: Cleanup unused code and update module structure - ([88523f0](https://github.com/h-michael/kabu/commit/88523f05d7b3673a9a9c361bac9032c75b64afd2))
- **docs**: Add template variable documentation to repo_config_template - ([907d0b8](https://github.com/h-michael/kabu/commit/907d0b854e0bae7437162a61f56493a5afeae73c))
- **fix**: Clear state when navigating back in interactive add flow - ([c24b9d7](https://github.com/h-michael/kabu/commit/c24b9d7957a3a09a5bd16573b01853d65d3c837f))
- **feat**: Add help modal to interactive flows - ([6d1eb15](https://github.com/h-michael/kabu/commit/6d1eb1533279e4402af0f9e2e93806fd02474da9))
- **feat**: [**breaking**] Migrate config path from .gwtx.yaml to .gwtx/config.yaml - ([d5c186d](https://github.com/h-michael/kabu/commit/d5c186dda8ab7d534b9bc68eed86d7e2f352a653))
- **feat**: [**breaking**] Rename CLI from gwtx to kabu - ([65e185b](https://github.com/h-michael/kabu/commit/65e185b13e5b9cb24e47185b13ae2015e777fe1e))
- **refactor**(interactive): Simplify search input and rename log to history - ([eb5b412](https://github.com/h-michael/kabu/commit/eb5b41268103387db37d301ae62fdd923963d766))
- **refactor**(interactive): Extract common layout into UiLayout struct - ([1efdf6d](https://github.com/h-michael/kabu/commit/1efdf6d2d5110ac1ff66211b6b5922b29e772b95))
- **feat**(config): Add TOML configuration format support - ([e4a2ce7](https://github.com/h-michael/kabu/commit/e4a2ce7caf9bbe4dbc53627c81280217dd23c1a4))
- **feat**(hook): Provide environment variables to hooks - ([a310b3a](https://github.com/h-michael/kabu/commit/a310b3a83f48563b026b7b3fd8956be36bdefb07))
- **feat**(config): Add #:schema directive to TOML templates - ([163fd43](https://github.com/h-michael/kabu/commit/163fd4319bb3679957110c0f0e586135b7d68277))
- **fix**(hook): Rename GWTHOOK_SHELL to KABUHOOK_SHELL - ([bbe773b](https://github.com/h-michael/kabu/commit/bbe773bbe3910fba8b3379981ed52db0ea9f6b1a))
- **fix**(interactive): Preserve Windows drive prefix in normalize_path - ([2c74f04](https://github.com/h-michael/kabu/commit/2c74f0438492f2f921d0587bdada3e8445f829f4))
- **docs**(examples): Update hooks platform support description - ([6f57628](https://github.com/h-michael/kabu/commit/6f57628af9d7e3a1efe050cfc42e9033fd659335))
- **fix**(config): Reject Windows drive-relative paths in validation - ([ef8b1db](https://github.com/h-michael/kabu/commit/ef8b1db5b2c00d7095d87fbd7b20eb621f907163))
- **chore**(ci): Bump taiki-e/upload-rust-binary-action from 1.27.0 to 1.28.0 - ([ea2f91c](https://github.com/h-michael/kabu/commit/ea2f91c87bcb162be4c6f38a004b97519ad65bd8))
- **chore**(deps): Update Cargo.lock - ([3d97aeb](https://github.com/h-michael/kabu/commit/3d97aebe1e0dfe5530e54cec74372b4fea1aeed4))
- **feat**: Add glob pattern support for copy operations - ([f5887bb](https://github.com/h-michael/kabu/commit/f5887bbb3eadbdc9bcd65b9adc664e6b1c862ce6))
- **feat**: Add readline keybindings for text input - ([b0bc936](https://github.com/h-michael/kabu/commit/b0bc9360e609b45d30f7904f853ece88ad383d16))
- **refactor**: Rewrite docs, help text, and examples - ([bbbd385](https://github.com/h-michael/kabu/commit/bbbd38569f0d2b0d036e005654a0b1c2b7980b38))
- **chore**(ci): Bump orhun/git-cliff-action from 4.7.0 to 4.7.1 - ([833864a](https://github.com/h-michael/kabu/commit/833864a23dbd0129f7cd7761e498fc700232de35))
- **chore**(ci): Bump taiki-e/upload-rust-binary-action from 1.28.0 to 1.28.1 - ([7ccc049](https://github.com/h-michael/kabu/commit/7ccc049a1b0962da1170556be01344c931dadf8b))
- **chore**(ci): Bump actions/cache from 5.0.3 to 5.0.4 - ([2f417b6](https://github.com/h-michael/kabu/commit/2f417b6079f67438f4a556dc28c99ca5668f7f82))
- **chore**(ci): Bump docker/setup-buildx-action from 3.12.0 to 4.0.0 - ([e813f6f](https://github.com/h-michael/kabu/commit/e813f6f5d36f812188cf7cebad7d3323e6587433))
- **chore**(ci): Bump softprops/action-gh-release from 2.5.0 to 2.6.1 - ([ada66bc](https://github.com/h-michael/kabu/commit/ada66bcec08f08a4cdc298649eb2bbaff2545e8e))
- **chore**(ci): Bump taiki-e/upload-rust-binary-action from 1.28.1 to 1.29.1 - ([f896c76](https://github.com/h-michael/kabu/commit/f896c769e8175ebd6f5aa58902264959b0081ebc))
- **fix**: Skip tracked directories in glob link expansion with skip_tracked - ([5267500](https://github.com/h-michael/kabu/commit/526750013d71664ad36910aa5aef4cbd035bc4f2))
- **fix**: Adapt to clap_mangen 0.3 and sha2 0.11 breaking changes - ([8cde812](https://github.com/h-michael/kabu/commit/8cde8127f2cba4b7889c35396ba61e62eeac22c5))
- **fix**: Delete newly created branch on setup rollback - ([f433a1c](https://github.com/h-michael/kabu/commit/f433a1c725fe9dfc41874dc00adecea790d7591d))
- **feat**: Add on_setup_failure config for rollback behavior - ([079873b](https://github.com/h-michael/kabu/commit/079873b121744d7c0e843c874bcd07f38981fdaf))
- **docs**: Update schema and CLI help for on_setup_failure config - ([773a2f8](https://github.com/h-michael/kabu/commit/773a2f8da218af754ed16bc922807b98e6aa23ca))
- **fix**: Add on_setup_failure field to test config in trust.rs - ([b30ea69](https://github.com/h-michael/kabu/commit/b30ea69daa9c787e87ab770baadeac5abd0e79f7))
## [0.5.0](https://github.com/h-michael/kabu/compare/v0.4.0..v0.5.0) - 2026-01-14


- **feat**: Add trusted publishing support for crates.io - ([22fc2d4](https://github.com/h-michael/kabu/commit/22fc2d439daa70a9e220a9956fa0ea39c8565f39))
- **feat**: [**breaking**] Migrate configuration from TOML to YAML with JSON Schema - ([c2501c5](https://github.com/h-michael/kabu/commit/c2501c57bde59fe1bb0dffd15ec7ff5abaea5ea0))
- **fix**: Filter out symbolic refs from remote branch list - ([1c6000a](https://github.com/h-michael/kabu/commit/1c6000aca2277357fe75e7b4c0ff4443be0e9c61))
- **fix**: Reject unknown fields in YAML configuration - ([0f67c64](https://github.com/h-michael/kabu/commit/0f67c64afa29caf0a8b9ce4e349bf7f4f05deaf2))
- **feat**: [**breaking**] Add branch_template support for interactive branch creation - ([4d0ca0e](https://github.com/h-michael/kabu/commit/4d0ca0edcddf5e42189e5c00b9be2e5dd6c3f10c))
- **feat**: [**breaking**] Require double braces for template variables - ([977fcf4](https://github.com/h-michael/kabu/commit/977fcf498e042d5090f20aca5a17d4a937431674))
- **feat**: Add clippy lints configuration - ([d91de6f](https://github.com/h-michael/kabu/commit/d91de6f235decb04f7ee9279669edc439f498614))
- **fix**: Clear screen immediately when entering interactive mode - ([0bd6cae](https://github.com/h-michael/kabu/commit/0bd6caebf771bc235cfb2d081daf6d57a162218a))
- **refactor**: Move color options from global to per-command scope - ([5c9814f](https://github.com/h-michael/kabu/commit/5c9814fb5f7b7ddb7ffa4c615e8245af7e2dcb7f))
## [0.4.0](https://github.com/h-michael/kabu/compare/v0.3.0..v0.4.0) - 2026-01-13


- **feat**: Add hooks with trust mechanism - ([8f77ecf](https://github.com/h-michael/kabu/commit/8f77ecfacc8ebf0c12c0ade4d9c603d1874319da))
- **feat**: Add gwtx list command - ([de2f16d](https://github.com/h-michael/kabu/commit/de2f16d3c6c8ec5f5d05b7859d799640b2f1e31d))
- **feat**: Add hook description field and color output options - ([4a222db](https://github.com/h-michael/kabu/commit/4a222dbe83eaf30b323e178f1f82677b4839089d))
- **refactor**: Improve code quality and documentation - ([48e55bb](https://github.com/h-michael/kabu/commit/48e55bbb47ac96c841043b066b630ed30d0d4466))
- **feat**: Integrate skim fuzzy finder for Unix platforms - ([0178cae](https://github.com/h-michael/kabu/commit/0178cae33d95e8f675a41a64b717d3b9f5552809))
- **fix**: Enable directory symlinks with glob patterns - ([fcab10c](https://github.com/h-michael/kabu/commit/fcab10cc2abe578fd74d40705d5745061ee7f162))
- **feat**: Add worktree path configuration with variable expansion - ([425c5ca](https://github.com/h-michael/kabu/commit/425c5caf9074061ef4d3a1644a8b5a2701e47ea4))
- **feat**: Add color output to remove command warnings - ([5eb286b](https://github.com/h-michael/kabu/commit/5eb286baf2a70a3621b9521f04bdf0180dcccf08))
- **docs**: Organize examples into dedicated directory - ([a57e780](https://github.com/h-michael/kabu/commit/a57e780e7bd703304a767183f1b29d493f686a96))
## [0.3.0](https://github.com/h-michael/kabu/compare/v0.2.0..v0.3.0) - 2026-01-11


- **chore**(deps): Add Dependabot configuration - ([672b7a8](https://github.com/h-michael/kabu/commit/672b7a8e74e8f16c73369e05aebc9fb16c7d09bf))
- **docs**: Add contributing guide - ([af4804e](https://github.com/h-michael/kabu/commit/af4804efb89fe09118ab2520b1b9a87d6d72ef08))
- **feat**: Add remove command - ([16fcf61](https://github.com/h-michael/kabu/commit/16fcf610de135fad908301d756a362b0808ffadd))
- **docs**: Add missing git worktree options to README - ([99ba301](https://github.com/h-michael/kabu/commit/99ba301d03af3bcf9a2697a6cdd610b28e7178e4))
- **chore**: Update git-cliff configuration - ([df8c7fb](https://github.com/h-michael/kabu/commit/df8c7fb78ae37b39220e02fb78bfb78977f4472d))
- **chore**(ci): Bump actions/checkout from 4.3.1 to 6.0.1 - ([0da41e2](https://github.com/h-michael/kabu/commit/0da41e2d011c696dcf19e745759ff9dd4fcde064))

## New Contributors

* @dependabot[bot] made their first contribution

## [0.2.0](https://github.com/h-michael/kabu/compare/v0.1.2..v0.2.0) - 2026-01-11


- **docs**: Add INSTALL.md and flake.nix - ([d61ab5a](https://github.com/h-michael/kabu/commit/d61ab5a20b974d6984bf173c2fc327b0c5f24a10))
- **docs**: Add badges to README - ([d6059dd](https://github.com/h-michael/kabu/commit/d6059dd005245725162c4b70f196ca6c03413471))
- **feat**: Add glob pattern support with skip_tracked option - ([bd75501](https://github.com/h-michael/kabu/commit/bd755011d7209b1d251a51ae5e1e08809a154d7e))
- **docs**: Improve config examples with realistic use cases - ([0a1676e](https://github.com/h-michael/kabu/commit/0a1676e560d187fee6733396959bef26e91d8537))
- **chore**: Bump version to 0.2.0 - ([3e7e1a4](https://github.com/h-michael/kabu/commit/3e7e1a477ccfa41a0d3f1c0fb75a88d769782853))
## [0.1.2](https://github.com/h-michael/kabu/compare/v0.1.1..v0.1.2) - 2026-01-05


- **chore**: Bump version to 0.1.2 - ([1af2b0d](https://github.com/h-michael/kabu/commit/1af2b0d1c47a7fc984e1005e2b7a1af4f3130f54))
## [0.1.1] - 2026-01-05


- **refactor**: Make config file optional - ([9a51929](https://github.com/h-michael/kabu/commit/9a5192909fb4ee6fd137e7d77a8e4ddaefba5ecf))
- **fix**: Detect Unix-style absolute paths on Windows - ([0bce1cd](https://github.com/h-michael/kabu/commit/0bce1cddd7eb81c1cb5d26f78cc6ba097e747c31))
- **fix**: Add write permission for release workflow - ([fd91b72](https://github.com/h-michael/kabu/commit/fd91b7296f7164b6f7799bd2a4db3a1ef0d82171))
- **chore**: Bump version to 0.1.1 and use draft releases - ([93762c5](https://github.com/h-michael/kabu/commit/93762c5ae7da689cdec03547f0d69dad9fb444b4))

## New Contributors

* @h-michael made their first contribution in [#5](https://github.com/h-michael/kabu/pull/5)

<!-- generated by git-cliff -->
