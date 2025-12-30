## Acesso ao Servidor FTP

Para acessar o servidor **FTP**, utilize as credenciais fornecidas pela **Locaweb**, conforme ilustrado nas imagens abaixo.  
Preencha corretamente os campos **Host**, **Usuário** e **Senha** no cliente FTP (FileZilla). A **Porta** não precisa ser informada.

![Acesso FTP – Credenciais](https://github.com/user-attachments/assets/2c3f551a-38f8-4320-93b6-4e8a3b0d6b11)

![Acesso FTP – Configuração](https://github.com/user-attachments/assets/d8c4b5a3-de40-4660-907f-491f1cbeb607)

---

## Protocolo e Criptografia

Em relação ao **protocolo e método de criptografia**, **priorize sempre a opção mais segura**, seguindo a ordem abaixo:

1. **SFTP**  
   Método mais seguro, pois utiliza criptografia nativa via SSH.  
   > Hospedagens mais antigas podem não oferecer suporte a SFTP.

2. **FTP com criptografia (FTPS)**  
   Caso o SFTP não esteja disponível, utilize FTP com TLS.

3. **FTP simples (não recomendado)**  
   Deve ser utilizado **apenas como último recurso**, pois não oferece criptografia.

---

## Métodos de criptografia disponíveis no FTP (FTPS)

Ao selecionar o protocolo **FTP**, estarão disponíveis as seguintes opções de criptografia:

### Use FTP explícito sobre TLS se disponível
Utiliza criptografia TLS quando o servidor oferece suporte.  
Caso não esteja disponível, permite conexão sem criptografia.

> Opção intermediária, porém menos segura.

---

### Requer FTP sobre TLS explícito
Exige criptografia TLS explícita para todas as conexões FTP, garantindo a proteção das credenciais e dos dados durante a transferência.

> **Opção recomendada ao utilizar FTP.**

---

### Requer FTP sobre TLS implícito
Utiliza criptografia TLS desde o início da conexão, em uma porta dedicada.  
É um método seguro, porém mais antigo e menos comum.

---

### Usar somente FTP simples (inseguro)
Realiza transferências sem criptografia, enviando credenciais e dados em texto puro.

> **Não recomendado por motivos de segurança.**

---

Depois de configurar, clique em **Conectar** e o diretório raiz do servidor será aberto.

![Diretório Raiz](https://github.com/user-attachments/assets/590d8657-4ca0-436b-910a-ee2bd7dff587)

> Os arquivos estão localizados na pasta `_public_html_` ou `_web_`, dependendo da hospedagem.

---

## Editor de Arquivos

### Definindo o software padrão de edição
É necessário configurar qual programa abrirá cada tipo de arquivo. Para isso:

1. Clique em **Editar > Configurações > Edição de Arquivo**.  
2. Na tela que abrir, selecione **Usar Editor Personalizado** e defina o caminho do executável do programa que será o editor padrão.  

> Isso garante que o FileZilla abrirá os arquivos com o editor definido antes de tentar qualquer outro programa.

![Editor Personalizado](https://github.com/user-attachments/assets/18144120-4f64-4fa7-8cb0-dd2fe5a1f5f8)

---

### Especificando o editor por tipo de arquivo
1. Ainda na tela anterior, selecione **Usar Associações de Tipos de Arquivo**.  
2. No menu lateral, clique em **Associações dos Tipos de Arquivo**.  
3. No campo de texto que surgir, insira o comando no seguinte formato: tipo "caminho" -open

**Exemplo para arquivos PNG:**


> Isso configura o FileZilla para abrir arquivos do tipo especificado com o programa desejado, garantindo que o editor correto seja utilizado para cada extensão.

<img width="905" height="542" alt="image" src="https://github.com/user-attachments/assets/696e385f-3781-4a25-b28c-839469809b74" />

---

## Exportando Listas de Sites

Em alguns casos, é necessário exportar ou importar a lista de FTPs salvos.
Para isso, clique na opção **Arquivo > Exportar ou Importar**.

Este repositório contém um arquivo com uma lista de diversos FTPs atualmente ativos, que pode ser utilizado como base sempre que necessário. Caso queira exportar um arquivo XML, apenas selecione a opção **Exportar Entradas do Gerenciador de Sites**. Se quiser importar selecione o arquivo na janela de seleção do sistema.

---
## Documentação Completa

A documentação oficial do FileZilla, incluindo guias de uso rápido e instruções detalhadas, pode ser acessada no link abaixo:

[Documentação do FileZilla – Guia Rápido](https://wiki.filezilla-project.org/Using#Quick_Guide)


