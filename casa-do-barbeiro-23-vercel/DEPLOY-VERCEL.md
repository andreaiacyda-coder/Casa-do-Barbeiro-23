# Publicar no Vercel

Esta é uma página estática. Não usa framework, pacote npm, comando de build ou variáveis de ambiente.

## Pelo terminal

1. Extraia `casa-do-barbeiro-23-vercel.zip` em uma pasta.
2. Abra o PowerShell nessa pasta extraída.
3. Com o Vercel CLI instalado e conectado à sua conta, execute:

   ```powershell
   vercel --prod
   ```

Na primeira execução, o CLI pode pedir login e confirmação/criação do projeto. O diretório que contém `index.html` e `vercel.json` é a raiz a publicar.

## Pelo painel

O ZIP é um pacote de arquivos de origem. Extraia-o e conecte a pasta/repositório ao Vercel conforme o fluxo de importação do painel; não envie o ZIP como se fosse uma imagem ou arquivo de site já hospedado.

## Arquivos incluídos no ZIP

- `index.html`
- `vercel.json`
- `assets/css`, `assets/js` e `assets/images`

As ferramentas de localhost e os arquivos internos de planejamento ficam fora do pacote.
