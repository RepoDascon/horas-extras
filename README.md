# Horas Extras

App Android para controlar horas extras: registro de ponto, histórico, banco de horas e valor estimado (50% / 100% / noturno).

## Como gerar o APK

A cada push na branch `main`, o GitHub Actions compila o app.

1. Abra a aba **Actions** do repositório.
2. Clique na execução mais recente de **Gerar APK**.
3. Em **Artifacts**, baixe `HorasExtras-apk` (um .zip com o `app-debug.apk`).
4. No celular, abra o APK e permita "instalar apps desconhecidos".

Para rodar de novo sem push: Actions › Gerar APK › **Run workflow**.

O app em si é `app/src/main/assets/index.html`. Os dados ficam salvos no próprio aparelho.
