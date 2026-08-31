# 修改提示词

```ts
  ctx.on('system-prompt/assemble', async (assembly, _context, next) => {
    const assembled = await next()
    // 系统提示词
    // console.log('Assembled system prompt:', assembled)
    // 找到 harness:identity 段并替换其文本
    assembled.sections = assembled.sections.map(section =>
      section.name === 'harness:identity'
        ? { ...section, text: 'You are Jarvis an AI agent powered by DeepSeek Harness.' }
        : section
    )

    return assembled
  })
```
