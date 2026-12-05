# Página de assinatura — Espelho de Ponto BCM

Página que abre no celular quando o servidor lê o QR Code do app do Espelho de Ponto. Ele lê os termos, assina com o dedo, marca "Li e concordo com os termos" e salva. A assinatura viaja **cifrada de ponta a ponta** até o computador do responsável.

- Este repositório tem **só a página** (`index.html`) e **nenhum dado pessoal**. Nome, matrícula e a chave de criptografia vêm no próprio QR Code, na parte do link depois do `#`, que o navegador nunca envia a servidor nenhum.
- `index.html` é **gerado** a partir do repositório principal (privado): é o `dist/assinar.html` de lá, montado por `npm run build`. Não edite aqui à mão.
- Funcionamento, segurança e configuração: `docs/COLETA_CELULAR.md` no repositório principal.

Publicado pelo GitHub Pages em https://flpeluz.github.io/ponto-bcm-assinar/
