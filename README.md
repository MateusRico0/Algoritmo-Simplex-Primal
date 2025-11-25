# IA897 - Introdução à Otimização Matemática

### Algoritmo Simplex Primal Duas Fases

**Implementação:**
- Algoritmo Simplex Primal com abordagem de duas fases
- Regra de Bland para seleção de variáveis
- Resolução eficiente de sistemas lineares usando `numpy.linalg.solve`
- Detecção de casos especiais:
  - Problema ilimitado
  - Solução ótima única
  - Soluções ótimas múltiplas
  - Problema inviável

### 2. Algoritmo Frank-Wolfe para Otimização de Portfólio

**Implementação:**
- Algoritmo Frank-Wolfe
- Subproblemas lineares resolvidos com Simplex Primal
- Aplicação ao problema de otimização de portfólio quadrático

**Problema de Portfólio:**
- **Ativos:** 3 (Ações, Títulos, Depósitos)
- **Matriz de covariância Q:** 3x3
- **Retornos esperados (r̄):** [0.1206, 0.0785, 0.0632]
- **Faixa de retorno (ρ₀):** 6% a 10% com incrementos de 0.4%



## Estrutura do Código

### Funções Principais:

1. **`simplex_primal_two_phase(c, A, b, maximize=False, tol=1e-9, max_iter=200)`**
   - Implementação completa do Simplex Duas Fases
   - Suporte a problemas de minimização e maximização

2. **`frank_wolfe(Q, rbar, rho0, x0=None, max_iter=200, tol=1e-8)`**
   - Implementação do algoritmo Frank-Wolfe
   - Especializado para problemas de portfólio quadrático
   - Busca linear exata

3. **`run_and_display_lp_min(c, A, b, name="Problem")`**
   - Função auxiliar para execução e exibição de problemas LP

### Classes de Problemas:

- **Problemas Lineares (LP):** Formulação padrão com restrições de desigualdade
- **Problema Quadrático (QP):** Otimização de portfólio com restrições de retorno