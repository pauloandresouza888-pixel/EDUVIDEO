# Arcada — desafio de cirurgia oral

Aplicação web responsiva de estudo para cirurgia oral e exodontia. A tela inicial permite montar um desafio por quantidade, assunto, nível e formato. O modo de questões apresenta alternativas clicáveis, feedback comentado após cada escolha, marcador de revisão, atalhos de teclado e opção de ampliar o enunciado. Ao final, há resumo de desempenho e acesso direto à revisão dos erros.

## Recursos

- 20 questões reformuladas em nível acadêmico avançado/muito difícil, em casos clínicos, análise de assertivas e cálculo aplicado, com comentários e referências às páginas do manual.
- Trilhas por assunto, desafios de 5/10 questões ou maratona, e filtros de dificuldade.
- XP, nível, sequência de acertos, missão diária e feedback encorajador.
- Revisão das questões erradas, marcação para revisar, atalhos A–E/Enter e ajuste de texto.
- Progresso salvo localmente no navegador (`localStorage`).
- Layout responsivo para desktop e celular; efeitos sonoros opcionais.
- Folha de revisão em `folha-revisao-cirurgia-oral.pdf` (A4, uma página) e versão HTML imprimível em `folha-revisao.html`.

## Executar

Abra `index.html` no navegador ou sirva a pasta localmente:

```bash
python3 -m http.server 4173 --bind 0.0.0.0
```

Depois acesse `http://localhost:4173`.

O banco cobre os principais temas de cirurgia oral e exodontia indicados no manual, sem questões sobre COVID-19. Os itens são autorais, em formatos comuns de provas; não são transcrições nem estão atribuídos a bancas específicas. Material de estudo: protocolos institucionais e avaliação profissional prevalecem na prática clínica.
