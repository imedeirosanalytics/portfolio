# Portfólio · Isabela Medeiros

Site pessoal de portfólio: projetos de análise de dados e automação, experiência e contato.

**No ar:** https://isabela-medeiros.vercel.app

## O que tem no site

- **Nome interativo:** o nome é desenhado com caracteres de dados em um `<canvas>`; cada caractere tem uma posição de origem e volta para ela com uma mola amortecida, e perto do cursor recebe uma força tangencial que forma o redemoinho.
- **Estudos de caso** com a pergunta de negócio, os achados, como foi feito e links para o dashboard e o código.
- **Perfil em consultas SQL:** consultas prontas sobre tabelas montadas a partir do currículo.
- **Assistente de IA** que responde só com base no currículo (`api/chat.js`, função serverless na Vercel com o AI Gateway). Fica desligado até a variável `AI_CHAT_ENABLED=1` ser definida; as perguntas sugeridas funcionam sempre.

## Tecnologias

HTML, CSS e JavaScript puros, sem framework e sem etapa de build. Fontes IBM Plex. Função serverless em Node.js.

## Estrutura

```
portfolio/
├── index.html      # página, estilos e scripts
├── img/            # prints dos projetos (WebP)
└── api/chat.js     # assistente de IA (Vercel Function)
```

## Como rodar localmente

```bash
python -m http.server 8000
# abra http://localhost:8000
```

## Autora

Isabela Medeiros de Araujo · Análise de dados e automação · Belo Horizonte · Remoto
