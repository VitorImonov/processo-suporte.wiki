## Chamado: Erro de redirecionamento para o mapa após salvar imóvel 
(Para consulta no Tom Ticket está #12120)

### Resumo
Ao salvar um imóvel no painel administrativo, o sistema **não está redirecionando para a tela de mapa**, conforme comportamento esperado.

---

### Cliente
**Site:** https://www.laisaazevedocorretora.com.br  
**Contato:** +55 35 9727-4574  

---

### Contexto do Problema
Dentro do painel administrativo, após o cadastro ou edição de um imóvel, o fluxo deveria redirecionar o usuário para a tela de mapa (exibição/posicionamento do imóvel).  
Atualmente, após o salvamento, o redirecionamento **não ocorre**, interrompendo o fluxo esperado.

---

### Passo a Passo para Reproduzir
1. Acessar o painel administrativo
2. Criar ou editar um imóvel
3. Preencher os dados normalmente
4. Clicar em **Salvar**

---

### Comportamento Atual
- O imóvel é salvo corretamente
- O sistema **não redireciona para a tela de mapa**
- O usuário permanece na mesma tela ou é redirecionado incorretamente

---

### Comportamento Esperado
- Após salvar o imóvel, o sistema deve:
  - Redirecionar automaticamente para a tela de mapa
  - Permitir a visualização ou ajuste da localização do imóvel

---

### Impacto
- Quebra de fluxo operacional
- Necessidade de navegação manual pelo usuário
- Risco de imóveis ficarem sem localização definida

---

### Informações Técnicas (se conhecidas)
- Tela/arquivo responsável pelo salvamento: **(não informado)**
- Método de envio: **POST**
- Redirecionamento esperado via:
  - JavaScript ou
  - Header `Location` no backend

---

### Observações
- Não foi relatado erro visível na tela
- Salvamento ocorre normalmente (problema não é no insert)
