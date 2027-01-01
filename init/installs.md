### Skills

pnpm dlx skills add https://gitlab.com/gitlab-org/ai/skills -s commit-messages -a claude-code --copy -y

pnpm dlx skills@latest add mattpocock/skills -s ask-matt -s codebase-design -s code-review -s domain-modeling -s grill-with-docs -s grilling -s prototype -s research -s retro -s setup-matt-pocock-skills -s tdd -s to-spec -s to-tickets -s writing-for-agents -a claude-code --copy -y

pnpm dlx skills add https://github.com/chakra-ui/chakra-ui -s chakra-ui-builder -s chakra-ui-refactor -a claude-code --copy -y

pnpm dlx skills add https://github.com/shadcn-ui/ui -s shadcn -a claude-code --copy -y

### Linter + Test

#### General
pnpm add -D -E @biomejs/biome @stylistic/eslint-plugin eslint typescript-eslint vitest npm-run-all2

#### Expo
pnpm add -D -E @biomejs/biome @stylistic/eslint-plugin eslint typescript-eslint vitest npm-run-all2 eslint-plugin-expo
