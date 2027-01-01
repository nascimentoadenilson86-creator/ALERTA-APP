# ALERTA APP — versão 0.2 Android

## O que foi preparado
- Projeto-base com Capacitor para empacotar a aplicação web como app Android.
- Workflow do GitHub Actions para gerar um APK de teste.
- Manifesto e service worker para suporte básico de instalação/offline do conteúdo inicial.
- Ícones de aplicativo.

## Como gerar o APK
1. Crie um repositório novo no GitHub chamado `alerta-app`.
2. Extraia o ZIP e envie **todo o conteúdo** para a raiz do repositório.
3. No GitHub, abra a aba **Actions**.
4. Se aparecer, confirme **I understand my workflows, go ahead and enable them**.
5. Abra o workflow **Gerar APK Android - ALERTA APP** e toque em **Run workflow**.
6. Quando terminar com status verde (Success), abra a execução e baixe o artefato `ALERTA-APP-APK-debug`.
7. Extraia o ZIP baixado e instale `app-debug.apk` no Android, autorizando a instalação para essa origem se o aparelho pedir.

## Importante — segurança e limites
Esta versão é um APK de demonstração. O botão de emergência ainda grava o alerta somente no aparelho que o acionou. Não envia mensagens a outros celulares nem a empresas, não chama a polícia e não faz reconhecimento de voz em segundo plano. O cadastro permanece no armazenamento local do aparelho.

## Próxima fase antes de uso real
Precisaremos de backend e autenticação, autorização por papel (motorista, passageiro, central), associação passageiro-viagem, notificações push, localização compartilhada com consentimento, trilha de auditoria e proteção contra alertas falsos. Informações completas de placa e motorista devem ser entregues somente a destinatários autorizados e vinculados à viagem; demais usuários devem receber alerta regional sem dados pessoais.
