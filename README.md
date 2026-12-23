# fluorite

Bundle iOS compilado do app (Unity) `com.dts.freefireth` — Free Fire versão 1.135.1 (build 2019121487), iOS 15.0+.

O arquivo `fluorite.zip` (armazenado via Git LFS) contém o conteúdo do `.app` extraído do IPA original.

## Build

O workflow [`.github/workflows/build.yml`](.github/workflows/build.yml) roda em um runner **macOS** do GitHub Actions e, a cada push na branch `main` (ou manualmente via **Actions → Run workflow**):

1. baixa o repositório com Git LFS;
2. extrai o `fluorite.zip` para `Payload/FreeFire.app`;
3. inspeciona os binários (Mach-O, arquitetura, Info.plist);
4. gera `FreeFire-unsigned.ipa` (sem assinatura);
5. assina o app com **assinatura ad-hoc** (`codesign --sign -`) e gera `FreeFire-adhoc.ipa`;
6. publica o artefato **FreeFire-ipa** com os dois IPAs, `SHA256SUMS.txt` e `build-info.txt`.

## Como baixar o artefato

1. Abra a aba **Actions** do repositório.
2. Clique no build mais recente com resultado verde.
3. Na seção **Artifacts**, baixe **FreeFire-ipa**.

Também é possível baixar pela linha de comando:

```bash
gh run download -R <usuario>/fluorite -n FreeFire-ipa
```

## Observações

- Sem um certificado de desenvolvedor Apple (`Apple Development` / distribuição), o macOS só consegue aplicar a assinatura ad-hoc. Para instalar no aparelho, é preciso re-assinar com seu próprio certificado (por exemplo com Sideloadly, AltStore ou o próprio Xcode).
- O IPA não assinado (`FreeFire-unsigned.ipa`) serve de base para ferramentas que fazem a assinatura por conta própria.
