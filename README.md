# Projeto de Cibersegurança — Simulação de Ransomware e Keylogger com Python

## 1. Apresentação

Este projeto foi desenvolvido como parte dos estudos práticos de Cibersegurança, com o objetivo de compreender o funcionamento de ameaças digitais, analisar seus comportamentos e conhecer medidas de prevenção e proteção.

Nesta segunda simulação, foram estudados dois tipos de malware: Ransomware e Keylogger. As atividades utilizaram Python para demonstrar conceitos de criptografia de arquivos, captura de informações digitadas e comunicação por e-mail utilizando SMTP.

O projeto possui finalidade exclusivamente educacional, com testes controlados e foco no aprendizado sobre segurança da informação.

## 2. Objetivos

- Compreender o funcionamento de um Ransomware.
- Conhecer os conceitos de criptografia e descriptografia de arquivos.
- Entender o funcionamento e os riscos de um Keylogger.
- Conhecer o envio de mensagens por meio do protocolo SMTP.
- Identificar comportamentos associados a ameaças digitais.
- Estudar medidas de prevenção, detecção e proteção contra malware.

## 3. Ferramentas e tecnologias utilizadas

- **Python:** linguagem utilizada no desenvolvimento das demonstrações.
- **Visual Studio Code:** ambiente de desenvolvimento.
- **Biblioteca Cryptography (Fernet):** utilizada nos estudos de criptografia e recuperação de arquivos.
- **Pynput:** biblioteca estudada para compreender a captura de eventos do teclado.
- **Smtplib:** biblioteca nativa do Python utilizada para comunicação por e-mail via SMTP.
- **Gmail:** serviço utilizado nos testes de comunicação por e-mail.

## 4. Primeira atividade — Simulação de Ransomware

### 4.1 Conceito

Ransomware é um tipo de malware que restringe o acesso aos dados da vítima, geralmente por meio de criptografia, e exige um pagamento para supostamente devolver o acesso aos arquivos.

### 4.2 Desenvolvimento da atividade

Foi realizada uma demonstração educacional utilizando arquivos de texto de teste e a biblioteca Fernet.

As etapas estudadas foram:

1. Geração de uma chave de criptografia.
2. Armazenamento e carregamento da chave.
3. Leitura do conteúdo de um arquivo.
4. Aplicação da criptografia.
5. Comparação entre o conteúdo original e o conteúdo criptografado.
6. Estudo do processo de descriptografia.

Também foi estudado o conceito de mensagem de resgate, utilizado em ataques reais de Ransomware.

### 4.3 Resultados observados

A demonstração permitiu visualizar a diferença entre um arquivo original, com conteúdo legível, e um arquivo após a aplicação da criptografia.

Durante os testes de recuperação, ocorreu um erro `InvalidToken`, indicando que a chave utilizada ou os dados processados não passaram pela validação necessária da Fernet.

Esse resultado foi registrado como uma dificuldade técnica da simulação e reforçou a importância de preservar as chaves de criptografia e validar os arquivos antes de qualquer tentativa de recuperação.

## 5. Segunda atividade — Estudo de Keylogger

### 5.1 Conceito

Keylogger é um tipo de software capaz de registrar informações digitadas por meio do teclado. Dependendo de sua implementação, pode ser utilizado para monitorar atividades sem autorização e comprometer informações confidenciais.

### 5.2 Desenvolvimento da atividade

Foi estudado o uso da biblioteca Pynput para compreender como eventos do teclado podem ser monitorados.

Também foi explorada a comunicação por e-mail utilizando SMTP, com o objetivo de compreender como aplicações Python podem transmitir mensagens eletrônicas.

A atividade permitiu analisar os riscos associados à captura de informações digitadas e ao envio de dados para outros destinatários.

Por segurança, a documentação não disponibiliza código de captura global de teclas ou de envio de registros privados. O foco é apresentar os conceitos estudados e os riscos envolvidos.

### 5.3 Resultados observados

Foram realizados testes de comunicação por e-mail e registrados os resultados obtidos durante a atividade.

A simulação contribuiu para compreender como mecanismos de captura de informações e comunicação podem ser utilizados indevidamente por softwares maliciosos.

## 6. Medidas de prevenção e proteção

Para reduzir os riscos relacionados a essas ameaças, algumas medidas importantes são:

- **Antivírus e antimalware:** identificar e bloquear programas maliciosos.
- **Firewall:** controlar conexões de entrada e saída da rede.
- **Backups:** manter cópias de segurança atualizadas dos arquivos.
- **Atualizações:** manter sistemas operacionais e aplicações atualizados.
- **Autenticação multifator (MFA):** adicionar uma camada extra de proteção às contas.
- **Princípio do menor privilégio:** conceder apenas as permissões necessárias.
- **Conscientização:** evitar arquivos e links suspeitos e utilizar fontes confiáveis para downloads.
- **Monitoramento:** observar comportamentos incomuns de aplicações e conexões de rede.

## 7. Aprendizados adquiridos

Durante esta atividade, foi possível aprofundar conhecimentos sobre:

- Funcionamento de ameaças digitais.
- Criptografia simétrica utilizando Fernet.
- Manipulação de arquivos com Python.
- Conceitos de captura de eventos do teclado.
- Comunicação por e-mail utilizando SMTP.
- Riscos relacionados ao comprometimento de informações.
- Importância de backups e boas práticas de segurança.

A atividade também demonstrou a importância de testar códigos em ambientes controlados, preservar dados e compreender os erros que podem ocorrer durante a execução.

## 8. Conclusão

A segunda simulação contribuiu para ampliar os conhecimentos sobre ameaças digitais e técnicas utilizadas em ataques cibernéticos.

O estudo de Ransomware permitiu compreender a importância da criptografia, do gerenciamento de chaves e da recuperação segura de dados. Já o estudo de Keylogger demonstrou os riscos associados ao monitoramento de atividades do teclado e à exposição de informações confidenciais.

Além da parte prática, o projeto reforçou a importância de medidas preventivas, monitoramento e conscientização dos usuários.

**O conhecimento dessas ameaças é fundamental para desenvolver uma postura preventiva e contribuir para a proteção de sistemas e informações.**

## 9. Evidências da atividade

As evidências visuais dos testes e estudos realizados estão disponíveis na pasta `images` deste repositório.

