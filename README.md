# Espaço Memória — Nave do Conhecimento do Engenhão

Versões e suporte do projeto de captura de fotos e vídeos da Nave do Conhecimento do Engenhão, sob gestão da IDACO, no Rio de Janeiro/RJ.

**Versão atual: v1.11.0, destinada a testes internos.** Os termos institucionais ainda são minutas e precisam de preenchimento e aprovação antes do atendimento público. O teste interno simplificado não constitui autorização para esse atendimento.

## Baixar os pacotes

Acesse o [portal de downloads da equipe](https://espaco-memoria-engenhao.cachorraobrz.chatgpt.site/), informe a senha fornecida pelo responsável e escolha o pacote do computador:

| Pacote | Equipamento e função |
| --- | --- |
| **Servidor PC 4** | Acervo local, painel administrativo e vídeos aprovados em loop. Prepare este computador primeiro. |
| **Acesso PCs 1, 2 e 3** | Postos com câmera para foto ou vídeo, revisão e envio ao acervo. |
| **Exibição PC 5** | Tela de fotos em até seis bolhas móveis sobre um vídeo de fundo. |

Depois de baixar, extraia o ZIP inteiro e abra **COMECE-AQUI.txt**. O pacote do servidor orienta os testes internos e a preparação posterior da rede. Os componentes de execução são obtidos separadamente conforme o manual; não é necessário enviar arquivos ou dados de participantes ao GitHub.

Os cinco computadores usam Windows 10 Pro ou Windows 11 Pro, em versão de 64 bits e com suporte de segurança adequado. Na operação em rede, o PC 4 centraliza o acervo; os dados não ficam armazenados neste repositório.

## Testes internos e atendimento público

O preparador do Servidor usa por padrão testes internos em HTTPS na rede, com pasta e contas próprias em `dados-testes-internos-rede`. Há também um iniciador opcional para testes locais isolados em localhost, com outra pasta. Seu fluxo é nome, termo único, aceite e foto/vídeo, sem solicitação de faixa etária. Os registros são identificados como teste e não comprovam maioridade ou autorização de responsável. Não misture essa base com o acervo normal.

Na operação normal, a seleção de faixa etária e as proteções para menores permanecem. A instituição deve finalizar os termos, confirmar responsabilidades e prazos e validar a conferência das autorizações antes de liberar o uso público. Também é necessária a conferência real de câmeras, microfones, rede, certificados e telas.

Os atalhos dos postos abrem o aplicativo em modo quiosque. **Ctrl+Q encerra o quiosque**; o fechamento comum da janela fica bloqueado. Esse comportamento não impede o encerramento por controles de segurança do Windows, como Ctrl+Alt+Del, nem por um administrador. O painel de administração do PC 4 continua separado, no navegador.

## Versões publicadas aqui

Este repositório público contém somente orientações, relatos de problemas e arquivos de distribuição cifrados. O código do programa e do portal é mantido separadamente no repositório privado `WizardNeko94/nave-engenhao-espaco-memoria-codigo`; seu acesso exige autorização no GitHub.

A [release v1.11.0](https://github.com/WizardNeko94/nave-engenhao-espaco-memoria/releases/tag/v1.11.0) contém:

- `Nave-Engenhao-Servidor-v1.11.zip.enc`
- `Nave-Engenhao-Acesso-v1.11.zip.enc`
- `Nave-Engenhao-Exibicao-v1.11.zip.enc`

Esses assets `.enc` não são ZIPs de instalação diretos. Use o portal: ele valida a senha no servidor e entrega o ZIP correspondente. Não publique aqui pacotes em claro, senhas, chaves, certificados privados, bancos ou acervos de participantes.

As próximas versões aparecerão em [Releases](https://github.com/WizardNeko94/nave-engenhao-espaco-memoria/releases). Atualizações devem seguir o manual da versão, com backup e preservação separada dos dados normais e dos testes internos.

## Relatar um problema

Abra um [relato de problema](https://github.com/WizardNeko94/nave-engenhao-espaco-memoria/issues/new?template=bug_report.yml) e informe a versão instalada, o computador/função, o Windows, os passos e o resultado esperado e observado.

**As issues são públicas.** Não envie fotos, vídeos ou qualquer imagem de participantes; não inclua nomes pessoais, senhas, chaves, protocolos de autorização ou conteúdo do acervo. Se copiar uma mensagem ou trecho de log, revise e remova dados pessoais e credenciais. Descreva o problema com dados sintéticos sempre que possível. O GitHub não é o canal para pedidos sobre imagens de participantes; encaminhe-os à equipe responsável pelo espaço.
