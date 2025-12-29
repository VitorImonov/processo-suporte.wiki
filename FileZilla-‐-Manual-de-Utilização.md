## Acesso ao Servidor FTP (Servidores Linux)

Para acessar o servidor **FTP**, utilize as credenciais fornecidas pela **Locaweb**, conforme ilustrado nas imagens abaixo.  
Preencha corretamente os campos **Host**, **Usuário** e **Senha** no cliente FTP (FileZilla), a **Porta** não é necessária.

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

Opção intermediária, porém menos segura.

---

### Requer FTP sobre TLS explícito
Exige criptografia TLS explícita para todas as conexões FTP, garantindo a proteção das credenciais e dos dados durante a transferência.

 **Opção recomendada ao utilizar FTP.**

---

### Requer FTP sobre TLS implícito
Utiliza criptografia TLS desde o início da conexão, em uma porta dedicada.  
É um método seguro, porém mais antigo e menos comum.

---

### Usar somente FTP simples (inseguro)
Realiza transferências sem criptografia, enviando credenciais e dados em texto puro.

**Não recomendado por motivos de segurança.**

---
Depois clique em conectar, o diretório raiz do servidor será aberto.

<img width="874" height="410" alt="image" src="https://github.com/user-attachments/assets/590d8657-4ca0-436b-910a-ee2bd7dff587" />

Os arquivos estão na pasta _public_html_ ou _web_ dependendo da hospedagem
 
---

## Editor de Arquivos

### Definindo Software padrão de edição.
Pode ser necessário configurar qual software abre cada tipo de arquivo que será utilizado, para definir isso clique em editar > configurações > edição do arquivo a seguinte tela será aberta: 

<img width="853" height="595" alt="image" src="https://github.com/user-attachments/assets/18144120-4f64-4fa7-8cb0-dd2fe5a1f5f8" />

Selecione Usar Editor Personalizado e defina o caminho correto. Depois escolha a opção "Usar as associações dos tipos de arquivos, se disponíveis".
Isso define primeiro qual será o editor padrão para os arquivos, o principal a ser utilizado. Caso esse software não conseguir abrir o arquivo  



 
