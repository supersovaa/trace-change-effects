# trace-change-effects

変更案を検討するときに、同じ出発点から変更前後の処理を追い、何が変わるかを確かめる AI エージェント向けのスキルです。

たとえば「空き領域を早めに返すと、新規確保は増えますか」と相談できます。[SKILL.md](SKILL.md) では、次の要求が来る時点で何が使用中かによって答えが変わる例を扱います。

## 導入

Codex で使う場合は、対象プロジェクトのルートで次を実行してください。

```sh
mkdir -p .agents/skills
git clone https://github.com/supersovaa/trace-change-effects.git .agents/skills/trace-change-effects
```

作業の種類ごとにスキルを選ぶ場合は、[呼び出し経路](SKILL.md#呼び出し経路) を参照してください。
