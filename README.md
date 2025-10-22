# Aula 10

Danilo Dante Siqueira

**Exercício Prático — Reuso de Código com Bibliotecas Externas**

## Parte 1

- Linguagem escolhida: JavaScript
- Bibliotecas escolhidas: Tailwind e Styled Components

| Biblioteca | Ultima Atualizacao | Dowloads semanais | Licença | Complexidade da API | Observações |
| --- | --- | --- | --- | --- | --- |
| TailwindCSS | 4.1.15 | 26.717.177  | MIT | Nivel facil | Se cria CSS na tag do componente |
| Styled component | 6.1.19 | 7.322.331 | MIT | nivel facil |  |
- Decisão Tecnica
    - Biblioteca escolhida: TailwindCSS
    - Motivo: possui uma alta documentaçao e facil de se entender e funcionalidades unicas e uteis
    - Alternativa descartada: Styled components - lib limitada, nao possui funcionalidades unicas que, se precisar, teria que fazer na mao (gambiarra)

# Módulo TailwindCSS e costumização

## 📦 Biblioteca utilizada
TailwindCSS (4.1.15)

## 🧰 Instalação
npm install tailwindcss @tailwindcss/vite

  Adicione as seguintes configuracoes em vite.config.ts
      import { defineConfig } from 'vite'
      import tailwindcss from '@tailwindcss/vite'

      export default defineConfig({
        plugins: [
          tailwindcss(),
        ],
      })

## ⚙️ Execução
npm run dev

## 🧩 Motivação
O módulo foi criado para demonstrar a facilidade utilizaçao da biblioteca.
Essa escolha foi por meio que o TailwindCSS e disso pode costumizar de maneira simples e com funcoes unicas (um exemplo: animacoes)

## 🔍 Saída esperada
Tela de uma escrito Hello Word, font negrito, cor de texto azul, com animaçao

