# Frases Motivacionais

Página que exibe frases motivacionais, feita com HTML, CSS e JavaScript puros.

## Funcionalidades

- Exibe uma frase inicial ao abrir a página
- O botão "Nova frase" sorteia outra frase de uma lista de 11 frases definida em `js/script.js` (o sorteio é aleatório e pode repetir a frase atual)

Não há backend nem persistência. O arquivo `js/script.js` mantém, comentada, uma versão anterior que percorria as frases em sequência.

## Estrutura

```text
.
├── index.html
├── css/style.css
└── js/script.js
```

## Como executar

Não há dependências nem etapa de build. Abra `index.html` no navegador ou sirva a pasta:

```bash
python3 -m http.server 8000
```

Depois acesse `http://localhost:8000`.

## Tecnologias

HTML5, CSS3 e JavaScript.
