# Documentação do Projeto:  em Python com Pygame

## 1. Visão Geral:

**Tecnologia Utilizada**: Python (3.12.10) + Pygame  
**Descrição**: Implementação do jogo utilizando a biblioteca Pygame para renderização gráfica e lógica do jogo.  
**Objetivo**: Criar uma versão funcional e modular do jogo com recursos básicos (controle da personagem, fases) e aberta a melhorias.

***


## 2. Descrição prévia do projeto:
**O que é o jogo?**  
O jogo é um jogo de fases criado em 2025 por Wemylly Joice Dutra Saraiva e Mariana Sâmara Azevedo Santos. O objetivo é desviar dos obstáculos (que surgem aleatoriamente na tela) até alcançar o próximo estágio e chegar cada vez mais perto da formatura.
### 2.1 Funcionalidades Principais
* Motor do Jogo:  
    - geração de obstáculos (bolinhas de papel, bancos, aves, pedras).
    - movimentação (pular e abaixar)
    - detecção de colisões e fim de fase.
    - sistema de pontuação e crescimento gradual da dificuldade.
    - Comando de voz ().  
* Interface Gráfica:  
    - Renderização do grid () e obstáculos.  
    - Telas de início/game over/ mapa de fases  
* Extras:
    - Efeitos sonoros (game over, movimentação, mudança de fase, finalização do jogo)  
### 2.2 Arquitetura do Código  
```  
jogo/  
├── principal.py                # Ponto de entrada (inicialização do Jogo)  
├── fase_1.py                   # Fase 1 do Jogo   
├── fase_2.py                   # Fase 2 do Jogo 
|   └── peca.py                 # Easter Egg (fase extra: peça)  
├── fase_3.py                   # Fase 3 do Jogo  
├── fase_4.py                   # Fase 4 do Jogo
└── ferramentas/                # Ferramentas
    └── principal.py            # Constantes (cores, tamanhos, sons)
```
