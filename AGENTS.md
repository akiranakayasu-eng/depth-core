# AGENTS.md (depth-core)

- 日本語・英語どちらでも可。公開向け文書（README、docs）は和英併記。 / Japanese or English; public docs are bilingual.
- アプリ名・アプリ固有の処理を入れない。人が映った実データ、IP・Wi-Fi の情報、機種 SDK の再配布物をコミットしない。試験は合成データで。 / No app names or app-specific logic; never commit real recordings of people, IP/Wi-Fi details or redistributed device SDKs; test with synthetic data.
- nodebase の基盤とアプリの境界ルール（アプリごとの違いは受け手のプラグイン）に従う。 / Follow nodebase's base-vs-app boundary rule (app differences are plugins on the receiving side).
