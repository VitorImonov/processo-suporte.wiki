## Chamado: Implementação de redirecionamento automático para o mapa após salvar imóvel

---

### Objetivo
Implementar o redirecionamento automático para a tela de mapa após o salvamento de um imóvel, garantindo que a localização seja definida ou ajustada imediatamente após o cadastro ou edição.

---

### Contexto Atual
Atualmente, após salvar um imóvel no painel administrativo, o sistema conclui o salvamento com sucesso, porém **não redireciona automaticamente para a tela de mapa**.  
Para definir ou ajustar a localização do imóvel, o usuário precisa navegar manualmente até essa tela.

---

### Descrição da Funcionalidade
Após o cadastro ou edição de um imóvel, o sistema deverá:

- [ ] Redirecionar automaticamente para a tela de mapa
- [ ] Permitir a visualização da localização do imóvel
- [ ] Permitir o ajuste da posição no mapa antes da finalização do processo

Regras de negócio:
- O redirecionamento deve ocorrer tanto em **insert** quanto em **update**
- O imóvel deve ser identificado automaticamente no mapa
- O fluxo atual de salvamento não deve ser impactado

---

### Fluxo Esperado
1. Usuário acessa o painel administrativo
2. Cria ou edita um imóvel
3. Preenche os dados normalmente
4. Clica em **Salvar**
5. O sistema redireciona automaticamente para a tela de mapa
6. Usuário visualiza ou ajusta a localização do imóvel

---

### Critérios de Aceite
Este chamado será considerado concluído quando:

- [ ] O redirecionamento ocorrer automaticamente após salvar o imóvel
- [ ] A tela de mapa abrir com o imóvel corretamente carregado
- [ ] Funcionar tanto para novos cadastros quanto para edições
- [ ] Não houver impacto negativo no fluxo atual de cadastro
- [ ] Funcionamento validado em:
  - [ ] Desktop
  - [ ] Mobile

---

### Impacto / Benefícios
- Melhoria no fluxo de cadastro de imóveis
- Redução de ações manuais do usuário
- Diminuição do risco de imóveis sem localização definida
- Melhor experiência no uso do painel administrativo

---

### Informações Técnicas (se aplicável)
- Módulo/Tela: **Cadastro de Imóveis**
- Backend: **PHP**
- Frontend: **JavaScript**
- Método: **POST**
- Redirecionamento via:
  - JavaScript ou
  - Header `Location` no backend

---

### Observações
- Não há erro no salvamento do imóvel
- O problema não está relacionado ao insert ou update no banco de dados
- A implementação deve apenas complementar o fluxo atual
