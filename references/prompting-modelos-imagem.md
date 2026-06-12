# Prompting para Modelos de Imagem com Referencia

Baseado em estudo operacional salvo em `/Users/alfa/reports/aprendizados/2026-06-11/prompting-thumbnails-imagem-referencia/`.

## Principio central

Nao pedir apenas "uma thumbnail sobre X". Construir uma cena:

1. Quem aparece.
2. O que esta acontecendo.
3. Qual problema o espectador reconhece.
4. Qual ganho fica visivel.
5. Qual curiosidade fica aberta.
6. Qual texto curto reforca a cena.
7. Qual palavra-chave central precisa aparecer.
8. Qual sentimento-chave o rosto deve transmitir.

## Palavra-chave central e sentimento

Antes do prompt final, identificar:

- Palavra-chave central: o termo especifico que ancora o assunto na mente do publico.
- Sentimento-chave: a emocao que faz a pessoa parar e clicar.
- Tom do publico: serio/profissional, educativo, polemico, entretenimento ou comedia.

Aplicacao:

- Em nichos serios, usar expressao firme, alerta, desconfiada ou preocupada, sem careta teatral.
- Em entretenimento/comedia, permitir expressao mais aberta ou exagerada, mantendo coerencia com a promessa.
- Colocar a palavra-chave central no texto principal ou secundario da thumbnail quando ela for reconhecivel e curta.


## GPT Images / OpenAI

Usar quando houver imagem anexada e necessidade de instrucao detalhada.

Formato recomendado:

```text
Use the attached image as the official character identity reference. Preserve [features].
Create a 16:9 YouTube thumbnail.
Title/hook: [...]
Scene: [...]
Composition: [...]
Text: [...]
Style: [...]
Avoid: [...]
```

## Gemini / Nano Banana

Usar linguagem natural e cena completa. Evitar lista solta de palavras-chave.

Formato recomendado:

```text
Using the attached reference image for the person's identity, create a 16:9 YouTube thumbnail showing [subject] doing [action] in [environment]. The scene should make the viewer instantly understand [problem] and feel curious about [missing answer]. Use [lighting/camera/style]. Add only the text "[short text]".
```

## Midjourney

Usar a imagem de referencia como influencia visual; nao prometer copia perfeita.

Formato recomendado:

```text
[reference image] Brazilian finance presenter facing camera, wrong bank door rejecting a strong company, right bank path glowing with BNDES approval, cinematic YouTube thumbnail, huge readable text "BANCO ERRADO", red rejection stamp, green approval light, dramatic close-up, high contrast --ar 16:9
```

## Firefly

Separar personagem, estrutura e estilo quando a interface permitir.

- Character reference: foto oficial do apresentador.
- Structure reference: composicao 16:9 com rosto grande de um lado e conflito visual do outro.
- Style: thumbnail premium de canal financeiro, contraste alto, texto grande.
