# NFR-UX-004 国際化（i18n）とタイムゾーン

## Snow Card
- **Requirement ID**: NFR-UX-004
- **Type**: Non-functional（Internationalization）
- **Description（INCOSE形式）**: 本システムは、日時表示および日時入力において、ユーザのタイムゾーン設定に基づいて表示し、内部保存はUTCで統一しなければならない。
- **Rationale**: 時差による誤解・業務ミスを防止するため。
- **Fit Criterion（受入基準/検証）**: タイムゾーン別のテストケースで表示・検索・集計結果が正しいことを確認し、データベースにUTCで保存されていることを確認する（テスト＋検査）。
- **Customer Satisfaction**: 3 / 5
- **Customer Dissatisfaction**: 4 / 5
- **Priority**: Should
- **Originator**: 開発／UX
- **Supporting Materials**: i18n設計、データモデル
- **Conflicts/Dependencies**: ログ時刻（NFR-OPS-009）と整合が必要。
