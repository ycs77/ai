# Install Skills

```bash
npx -y skills add ycs77/skills -g \
  -a codex \
  -s '*' \
  -y

npx -y skills add nutlope/hallmark -g -a codex -y
npx -y skills add danyuchn/iso-24495-skill -g -a codex -y
npx -y skills add tw93/kami -g -a codex -y
npx -y skills add herdrdev/herdr -g -a codex -s herdr -y
npx -y skills add stablyai/orca -g -a codex -s orca-cli -s orchestration -s orca-computer-use -y

npx -y @aiforui/install@latest \
  --token=abc.def \
  emil-animate \
  emil-animation-vocabulary \
  emil-apple-design \
  emil-ask-emil \
  emil-ask-lapse \
  emil-borrow-a-brain \
  emil-break-ui \
  emil-build-a-tool \
  emil-choreograph \
  emil-color \
  emil-design-eng \
  emil-design-foundations \
  emil-design-system-review \
  emil-design-system-setup \
  emil-design-vocabulary \
  emil-engineering-vocabulary \
  emil-find-animation-opportunities \
  emil-fix-layout-shift \
  emil-forms-and-inputs \
  emil-gestures \
  emil-get-creative \
  emil-improve-animations \
  emil-interaction-details \
  emil-interrupt-ui \
  emil-kitchen-sink \
  emil-learn-taste \
  emil-mobile-native \
  emil-package-my-work \
  emil-performance \
  emil-pick-ui-library \
  emil-prep-for-prod \
  emil-product-thinking \
  emil-prototype \
  emil-remove-animations \
  emil-review-animations \
  emil-surfaces \
  emil-touch-and-accessibility \
  emil-typography \
  emil-ui-polish \
  emil-ui-research \
  emil-ui-review \
  emil-unslop-design \
  emil-unslop-writing \
  --global
  # emil-animate-expo \
  # emil-ask-sonner \
  # emil-component-design \
  # emil-writing-skills \
mv ~/.claude/skills/emil-* ~/.agents/skills/
```

Link the skills directory to support the Gemini agent:

```bash
rm -rf ~/.gemini/skills
ln -sfn ../.agents/skills ~/.gemini/skills
```
