![ImCryptoCat · carteira fictícia](assets/banner.gif)

[Estudo de caso ↗](https://imsamuelcovalero.vercel.app/projects/crypto-finance-app) · [Carteira](#carteira-consolidada) · [Arquitetura](#arquitetura) · [English](README.md)

O mesmo ativo pode estar no lucro e no prejuízo ao mesmo tempo? Criei o ImCryptoCat para separar minhas posições principais das especulativas sem perder a visão do patrimônio total.

> Aplicação e código privados. LUM é um ativo inventado. Todos os preços, gráficos e saldos deste exemplo são fictícios. As ilustrações não são capturas de uma conta real.

## Carteira consolidada

**US$ 1.500 em quatro ativos fictícios** · 31 de março de 2026

[![Distribuição: LUM 40%, VEL 30%, NIM 20% e ORA 10%](assets/pt-distribution.png)](assets/pt-distribution.png)

Dos US$ 1.500, **US$ 600 estão em LUM**. O gráfico soma as duas estratégias uma única vez: US$ 450 na principal e US$ 150 na especulativa. São 75% e 25% da posição em LUM, não da carteira inteira.

Os outros US$ 900 estão em VEL (US$ 450), NIM (US$ 300) e ORA (US$ 150).

<details>
<summary>Ver evolução do patrimônio · 90 dias simulados</summary>

[![Patrimônio de janeiro a março, com resultado em aberto de US$ 60](assets/pt-worth.png)](assets/pt-worth.png)

Neste cenário, os outros três ativos permanecem estáveis e apenas LUM oscila. O custo total é de US$ 1.440. Sem vendas no período, os US$ 60 de ganho continuam em aberto.

</details>

Os dois gráficos vêm da aba de gráficos do ImCryptoCat, renderizada com uma série sintética. O exemplo individual abaixo também mostra como a interface reage quando o histórico de vendas não está disponível.

## Uma cotação, dois resultados

Imagine que eu compre duas unidades de LUM por US$ 100 cada e mais uma por US$ 160 na carteira principal. Na estratégia especulativa, compro uma unidade por US$ 180. Para simplificar, o exemplo não inclui taxas.

![Três compras, duas posições e patrimônio de US$ 600](assets/pipeline.gif)

A posição principal custou US$ 360 por três unidades, ou **US$ 120 por unidade**. Com a cotação fictícia de **US$ 150**, os resultados não realizados são:

| Estratégia | Custo | Valor | Resultado |
| --- | ---: | ---: | ---: |
| Principal | $360 | $450 | +$90 |
| Especulativa | $180 | $150 | −$30 |
| **Total** | **$540** | **$600** | **+$60** |

Uma média única de US$ 135 esconderia a perda de US$ 30. Consolido o valor de mercado, mas calculo quantidade, custo médio e resultado por estratégia.

## Por dentro do ImCryptoCat

Estas capturas combinam o gráfico real do Cat Trader View e o painel de resultados do ImCryptoCat em uma demonstração isolada. Os rótulos de estratégia são da demonstração. As duas posições usam a mesma série fictícia de 90 dias e o mesmo preço de fechamento.

**Principal · +US$ 90 (+25%)**

[![Posição principal](assets/pt.png)](assets/pt.png)

<details>
<summary>Comparar com a posição especulativa · −US$ 30 (−16,67%)</summary>

[![Posição especulativa](assets/pt-spec.png)](assets/pt-spec.png)

</details>

O exemplo fornece o custo das unidades em aberto, mas não confirma o histórico de vendas anteriores. Por isso o painel exibe o resultado em aberto e marca os resultados realizado e acumulado como indisponíveis, em vez de mostrar zero.

## Arquitetura

**React Router · Zustand · TypeScript · NestJS · TypeORM · PostgreSQL**

E se um CSV informar quatro unidades sem histórico de compras? O saldo é conhecido. O custo de aquisição, não. Inventar uma compra pela cotação de hoje apagaria essa diferença.

1. **Prévia.** Interpretar o arquivo como saldo absoluto, sem somar quatro novas unidades ao saldo anterior.
2. **Confirmação.** Aplicar apenas a prévia revisada. Repetir a mesma solicitação não duplica a importação.
3. **Gravação.** Gravar as mudanças em uma transação PostgreSQL com isolamento SERIALIZABLE. Uma falha reverte essa transação, não uma importação já concluída.

## O que verifico

Testes de posição cobrem vendas parciais e posições encerradas. Testes de integração com PostgreSQL verificam preservação do histórico, isolamento entre usuários e reversão em caso de falha. Se faltam custos ou preços históricos, o painel indica a lacuna em vez de inventar uma rentabilidade.

O ImCryptoCat está em uso pessoal e preparação para beta privado. Não executa ordens nem recomenda investimentos.

---

Samuel Covalero · [Portfólio](https://imsamuelcovalero.vercel.app/) · [Banner estático](assets/banner.png) · [Modelo de posições](assets/pipeline.png)


