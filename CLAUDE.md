# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

### Audio Material Handling

Audio files are served directly from `public/` but require route handling in `/api/audio-materials/[id]/route.ts` to stream content properly. Check existing implementation before modifying.

## Common Gotchas

- **Manifest out of sync**: Run `bun run build` to regenerate after adding content files
- **Audio not playing**: Check file exists in correct `public/{Subject}/audio-materials/` path
- **Subject not found**: Subject name must exactly match folder name in `public/`
- **Context errors**: Ensure `QuizProvider` wraps components that use `useQuiz()`
- **TypeScript errors on build**: Set `ignoreBuildErrors: true` in `next.config.ts` only as last resort
