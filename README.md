# Espaço Memória

Versões e suporte do aplicativo de captura de fotos e vídeos em rede local para Windows 10 Pro ou Windows 11 Pro x64.

**Versão atual: v1.14.0, destinada a testes internos.** O fluxo simplificado não libera atendimento público. Os termos e os procedimentos para menores precisam de revisão institucional antes desse uso.

## Baixar e instalar

No final do [site do Sigil, na seção Espaço Memória](https://wizardneko94.github.io/#espaco-memoria), informe a senha fornecida pelo responsável e use o botão correspondente:

| Botão | Instalador | Computador e função |
| --- | --- | --- |
| **Servidor** | `Espaco-Memoria-Servidor-v1.14.exe` | PC 4: acervo, painel administrativo e vídeos aprovados em loop. Prepare primeiro. |
| **Acesso** | `Espaco-Memoria-Acesso-v1.14.exe` | PC 1, 2 ou 3: escolha o número no assistente para preparar a captura. |
| **Exibição** | `Espaco-Memoria-Exibicao-v1.14.exe` | PC 5: função fixa de fotos em bolhas. |

Cada EXE instala somente a sua função. Abra-o e siga as telas: não é necessário extrair arquivos ou separar scripts. A primeira preparação precisa de internet para baixar os componentes oficiais; os clientes recebem somente o quiosque, enquanto Node.js e FFmpeg pertencem ao servidor. Os EXEs ainda não têm assinatura digital do editor. Se o Windows impedir a abertura, peça à equipe técnica para avaliar o arquivo obtido pelo Sigil.

No PC 4, o assistente solicita permissão administrativa, apresenta a pasta, o IPv4 local e a porta, normalmente 8443. O destino padrão é `C:\EspacoMemoria\Servidor`; uma instalação antiga em `C:\EspacoMemoria` pode ser reconhecida se contiver `server.js`. Acompanhe o progresso e, ao concluir, use **Salvar configuração dos outros PCs** para guardar `configuracao-posto.nave` num pendrive da equipe. Esse arquivo contém somente o certificado público e o endereço, sem banco, mídia ou senhas.

Nos assistentes Acesso e Exibição, selecione esse arquivo. Também são aceitos `servidor.json` com o CER na mesma pasta, ou o CER com a URL informada pela equipe. Compare o código SHA-256 mostrado com o do PC 4 e marque a confirmação apenas depois de conferir a igualdade. Essa etapa é obrigatória. Instale no usuário Windows que operará o posto; a confiança no certificado vale para esse usuário.

O assistente cria atalhos e **não inicia o servidor nem as telas automaticamente**. Abra o atalho do servidor no PC 4 e mantenha sua janela aberta. Depois do primeiro início, a equipe consulta as contas em `dados-testes-internos-rede/ACESSOS-INICIAIS.txt` e fornece a cada computador apenas sua senha. Use ADMIN no painel, VIDEOS na exibição do PC 4, CAPTURA1/2/3 nos acessos e FOTOS no PC 5.

Os atalhos dos postos abrem o quiosque em tela cheia, acima das janelas comuns. **Ctrl+Q encerra o quiosque**; o fechamento comum fica bloqueado. Controles administrativos do Windows continuam disponíveis. O painel do PC 4 abre separadamente no navegador, depois de fechar a exibição quando necessário.

## Atualizar e validar

Pare o atendimento e o servidor, faça backup e execute o EXE da mesma função, selecionando a pasta correta da instalação existente. Dados, mídias, componentes e certificados existentes são preservados; a atualização não move nem apaga o acervo. O assistente rejeita uma pasta de outra função ou uma configuração de servidor divergente. Confira o destino com a equipe em vez de forçar a substituição.

Os testes internos usam HTTPS na rede e uma base própria em `dados-testes-internos-rede`. O fluxo continua nome, termo único, aceite e foto/vídeo, sem faixa etária; não comprova idade ou autorização de responsável. O modelo jurídico permanece 1.11. Não misture essa base com o acervo normal. A operação pública exige decisões institucionais, termos preenchidos, procedimento para menores e validação dos equipamentos.

Os testes automatizados apoiam a revisão; confirme a instalação real, certificados, rede, webcams, microfones, áudio e comportamento das janelas nos cinco computadores. Os instaladores e os relatos de teste não contêm dados de participantes.

## Versões neste repositório

O repositório público contém orientações, relatos de problemas e anexos cifrados. O código e os EXEs de recuperação ficam no repositório privado `WizardNeko94/nave-engenhao-espaco-memoria-codigo`, sujeito à autorização no GitHub.

A [release v1.14.0](https://github.com/WizardNeko94/nave-engenhao-espaco-memoria/releases/tag/v1.14.0) usa os anexos:

- `Espaco-Memoria-Servidor-v1.14.exe.enc`
- `Espaco-Memoria-Acesso-v1.14.exe.enc`
- `Espaco-Memoria-Exibicao-v1.14.exe.enc`

Use os botões do Sigil: o serviço valida a senha e entrega o EXE correspondente. Os anexos `.enc` não são instaladores para abrir diretamente. Não publique pacotes em claro, senhas, chaves, certificados privados, bancos ou acervos de participantes. As próximas versões aparecem em [Releases](https://github.com/WizardNeko94/nave-engenhao-espaco-memoria/releases).

## Relatar um problema

Abra um [relato de problema](https://github.com/WizardNeko94/nave-engenhao-espaco-memoria/issues/new?template=bug_report.yml) com versão, função/número do PC, Windows, passos e resultado esperado e observado.

**As issues são públicas.** Não envie fotos, vídeos, nomes pessoais, senhas, chaves, banco, protocolos de autorização ou conteúdo do acervo. Revise qualquer mensagem ou trecho de log antes de anexar e remova dados pessoais e credenciais. Use dados sintéticos na descrição. Pedidos sobre imagens de participantes devem ser encaminhados à equipe responsável pelo atendimento, fora das issues públicas.