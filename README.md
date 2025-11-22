# MeuProjeto AR - instruções de deploy (Netlify)

Este projeto é um site estático simples (HTML e arquivos 3D). O `index.html` é a página principal e os ativos (por exemplo `Cap.glb`) devem ficar na raiz do repositório.

Instruções rápidas para testar localmente

1. Abra PowerShell na pasta do projeto:

```powershell
cd 'C:\Users\Leonardo Silva\Desktop\meuGloboAR'
# com Python 3:
python -m http.server 8000
# ou (se preferir) com Node.js:
npx http-server -p 8000
```

2. Abra http://localhost:8000 no navegador e permita acesso à webcam.

Deploy no Netlify

1. Recomendo usar o `netlify.toml` incluído: ele define `publish = "."` e um comando de build leve para sites estáticos.
2. Se você recebeu o aviso "Failed to fetch cache, continuing with build":
   - Normalmente é transitório. Tente redeploy (push de um commit pequeno) ou use a opção "Clear cache and deploy site" no painel do Netlify.

Como forçar um novo deploy (opções)

- Push de um commit simples:

```powershell
git add -A
git commit -m "Trigger Netlify deploy"
git push
```

- Criar um commit vazio (apenas para acionar o deploy):

```powershell
git commit --allow-empty -m "trigger netlify deploy"
git push
```

- Limpar cache e redeploy via Netlify UI: Site > Deploys > Trigger deploy (seta) > "Clear cache and deploy site".

Se o build falhar após o aviso de cache

- Cole aqui o trecho do log contendo as linhas após a mensagem "Failed to fetch cache..." — normalmente o erro fatal aparece mais abaixo e eu ajudo a diagnosticar.

Notas adicionais

- Se você planeja usar ferramentas que exigem Node (por exemplo, bundlers), adicione `package.json` e um lockfile (`package-lock.json`, `yarn.lock` ou `pnpm-lock.yaml`) ao repositório para garantir builds reprodutíveis e melhor uso de cache.
- O `netlify.toml` define `NODE_VERSION = "18"` para evitar incompatibilidades se alguma etapa do build exigir Node.
