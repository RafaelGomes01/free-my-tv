# TV dos pais (Samsung) — branch `tv-pais`

Versão do Free My TV para uma Samsung QN55Q60B (2022, Tizen 6.5, ~1,5 GB de memória), feita sobre a versão web
(`web/`, a mesma das LG e Samsung). Fica separada da `main` (a da Xiaomi), para poder mudar à vontade.

## O que esta versão tem de diferente
- Ecrã inicial vazio: sem saudação, hora nem data; só a prateleira por cima de fotos que mudam a cada minuto
  (`photos.local/`, ver abaixo). Sem os botões redondos do topo.
- Ao descer para a gaveta, a foto sobe com a prateleira e a gaveta fica por baixo, com margem.
- Gaveta: 3 entradas (a HDMI 1 chama-se **Caixinha**, com ícone de TV; a HDMI 2; e **Entradas**, uma lista com as
  restantes) + 3 atalhos (Todos os Apps, Ajustes do Início, Ajustes da TV), a toda a largura. Sem TV ao Vivo.
- Clima e calendário (só o mês) em dois cartões a meias. Sem cotações nem moedas (nada é pedido à Binance).
- Nomes das entradas: *Ajustes do Início → Entradas*, segurar OK numa entrada.
- *Ajustes do Início → Animações*: Automático / Suaves / Completas. A Samsung começa em Suaves, com transições mais
  curtas (medidas na TV: menos de metade dos engasgos acima de 50 ms).

## Ficheiros que ficam só no computador (`.gitignore`)
- `pais.properties` — a configuração desta TV (cidade, região, tema, ordem da prateleira, apps escondidos). Começa
  por copiar `pais.example.properties`.
- `photos.local/` — as fotos do fundo (JPEG 1920×1080). Fotos de família **nunca** vão para o GitHub.

## Atualizar a TV
Precisa do computador na mesma rede da TV, com o Modo de Programador ligado na TV (Host PC IP = este computador).

```bash
python3 tizen/build.py --config pais.properties --sign freemytv-samsung
python3 tizen/install.py <IP da TV>
```

- **Assinatura:** esta TV só aceita apps assinadas com um **certificado Samsung** ligado ao identificador dela (DUID).
  Um certificado Tizen genérico dá `install failed[118] ... Invalid signature`, com o distribuidor antigo ou o
  novo, em SHA-512 ou SHA-256, e o TizenBrew Installer também falha. O perfil `freemytv-samsung` foi criado com a
  ferramenta da Samsung (github.com/Samsung/tizen-agent-skills, `cert-manager-cli.js`: `samsung-login`,
  `generate-samsung-author`, `generate-samsung-distributor --duid-list <DUID>`) e `tizen security-profiles add` com
  as CAs `vd_tizen_dev_author_ca.cer` e `vd_tizen_dev_public2.crt`. A palavra-passe dos certificados é do dono.
- **Testar no computador antes:** `python3 tizen/build.py --config pais.properties --preview` e servir `out/tizen/`
  (por exemplo `python3 -m http.server 4740 --directory out/tizen`), numa janela de 1920×1080.
- **Abrir ao ligar a TV:** *Definições → Geral → Funções Inteligentes →* abrir a última app. Funciona nesta TV.
- **Apagar apps da Samsung:** não dá pelo SDB (`can not uninstall app`); só no comando.

## Trazer novidades da `main` ou do projeto original
```bash
git fetch upstream && git merge upstream/main     # ou: git merge main
```
Em conflitos, manter as mudanças marcadas com "TV dos pais" nos comentários de `web/`.
