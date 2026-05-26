# 4robots Config

Repositorio de configuracao remota para o projeto 4robots.

## version.json

Arquivo consultado pelo app Electron e pelo kernel radar para verificar atualizacoes.

```json
{
  "electron": {
    "version": "1.0.0",
    "url": "https://github.com/magneticcompany/4robots-config/releases/download/electron-v1.1.0/electron.zip",
    "changelog": "Descricao das mudancas"
  },
  "kernel": {
    "version": "1.0.0",
    "url": "https://github.com/magneticcompany/4robots-config/releases/download/kernel-v1.1.0/kernel.zip",
    "changelog": "Descricao das mudancas"
  }
}
```

## Como publicar uma atualizacao

1. Altere a `version` para a nova versao (semver)
2. Gere o .zip da pasta atualizada (electron/ ou kernel/)
3. Crie um Release neste repo com o .zip anexado
4. Atualize a `url` apontando para o asset do Release
5. Commit e push do version.json

O app detecta a nova versao automaticamente na proxima verificacao (a cada 5 minutos ou ao iniciar).
