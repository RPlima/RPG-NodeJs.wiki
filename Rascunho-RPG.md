# Conteúdo do nosso RPG (*EM PLANEJAMENTO*)

# Player
* Cada jogador deve ter um nome único que deve ser sua identificação.

## Inventário
* Os jogadores terão um único inventário não compartilhado do qual guardarão seus itens.
* Itens equipados vão estar no inventário com status de equipado.
* Cada jogador poderá equipar itens e aumentar seus status com eles.
* O inventário, por padrão, vai possuir um saco de moedas/gold. Assim sendo, irá guardar as moedas recebidas.

## Status
Os status do jogador são constituídos pelos atributos como: Life Points/Vida, Experiência, Ataque e Defesa.

### Life Points
* Todo player irá possuir life points (vida).
* Caso os life points cheguem a 0, o player morre.
* Morrer causa penalidades: Perder experiência e dinheiro/gold.
* Todo player começa com 100 de vida.

### Experiência
* O player terá níveis de experiência, que irá subir caso ele mate um monstro ou faça uma quest.  
* A cada nível aumentado, o player irá receber um aumento em seus status.
* Cada nível terá um checkpoint como marcador para o próximo nível e sua experiência vai aumentar 1.5X a cada nível do jogador. Exemplo: nível 1 = 
 0 a 1000 exp | nível 2 = 1000 a 2500.
* Se a experiência for abaixo do mínimo do nível atual do jogador ele irá descer um nível, voltando aos status base do nível anterior.

### Ataque
* O ataque do jogador aumenta conforme seu nível e itens.
* O dano do player é igual ao seu ataque base com desvio de 10%.

### Defesa
* A Defesa do jogador aumenta conforme seu nível e itens.
* A Defesa do player é igual a sua defesa base.


