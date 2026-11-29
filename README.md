# VibeDJ

Academia de música eletrônica para quem quer ir do ouvido iniciante ao DJ de pista.

🌐 **Site:** [https://vibedj-academy.vercel.app/](https://vibedj-academy.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/VibeDJ](https://github.com/JorgeRamalho/VibeDJ)

## Sobre

O VibeDJ é uma cabine de estudo no navegador. A trilha, a sala de aulas e o método PISTA treinam escuta, frase e intenção de transição. O simulador coloca dois players e um mixer na tela, com som gerado ali mesmo, sem faixa de terceiro. O laboratório lê a arquitetura de um groove — andamento, camadas e entradas — para montar uma versão própria, sem copiar a gravação.

## Funcionalidades

- Trilha em sete estações, do ouvido de cabine até a pista
- Sala com doze aulas, vídeos de referência, checklist e progresso salvo no navegador
- Conceitos de frase, harmonia e sinal, com faixas de BPM para praticar
- Método PISTA, com uma sessão de estudo de 45 minutos
- Simulador de dois players e mixer: jog, cue, pitch, hot cues, loop, equalização de três bandas, faders e pré-escuta
- Laboratório de engenharia reversa: leitura de áudio (andamento, tonalidade e código Camelot), grade de cadeiras, transplante de camadas entre faixas e pacote JSON para o LMMS
- Analisador opcional em Python para estimar o BPM e separar stems com Demucs

## Tecnologias

- HTML, CSS e JavaScript (módulos ES)
- Web Audio API, no simulador e na leitura de áudio
- ONNX Runtime Web, na separação de stems do laboratório
- Node.js, só para os testes (`node --test`)
- Python, no analisador opcional em `scripts/analisador/`

## Como executar

```bash
git clone https://github.com/JorgeRamalho/VibeDJ.git
cd VibeDJ
python3 -m http.server 8080
```

O site abre em `http://localhost:8080`. Sirva a pasta com um servidor local para os módulos JavaScript carregarem.

O `package.json` define um único script, o de testes:

```bash
npm test
```

O analisador de linha de comando está descrito em `scripts/analisador/README.md`.

## Estrutura do projeto

O mapa de pastas e de URLs está em [docs/estrutura-do-projeto.md](docs/estrutura-do-projeto.md). O índice da documentação fica em [docs/README.md](docs/README.md).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `pages/` | Trilha, sala, conceitos, método, estúdio, laboratório e simulador |
| `css/` e `js/` | Estilos e módulos da academia, do simulador e do laboratório |
| `assets/` e `meta/` | Imagens, ícone, manifesto e SEO |
| `docs/` | Documentação extra, inclusive o método de clonagem |
| `scripts/analisador/` | Apoio opcional em Python |
| `tests/` | Testes do laboratório, rodados com `npm test` |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
