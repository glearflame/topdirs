# topdirs

Utilitário de terminal para Linux que lista os diretórios por espaço ocupado em disco, com caminhos absolutos e exportação opcional em JSON.

**Bash 4+ · GNU coreutils · Linux**

Português (BR) · [English](README.md)

## Exemplo

```console
$ topdirs "$demo" -n 4 -d 1 --no-color --no-bar
> varrendo /tmp/topdirs-demo.XXXXXX (profundidade 1)

#       TAMANHO      %
 1     8.0MiB  53.3%   /tmp/topdirs-demo.XXXXXX/archive
 2     4.0MiB  26.6%   /tmp/topdirs-demo.XXXXXX/cache
 3     2.0MiB  13.3%   /tmp/topdirs-demo.XXXXXX/logs
 4     1.0MiB   6.6%   /tmp/topdirs-demo.XXXXXX/nome\nquebrado

4 pasta(s) · total varrido 15.0MiB · 0s
Filesystem único (-x). Use -X para incluir outros mounts.
```

Saída de um teste local da versão 1.0.0, com o sufixo do diretório temporário abreviado. Os tamanhos e percentuais podem variar conforme o sistema de arquivos.

## Instalação

```bash
git clone https://github.com/glearflame/topdirs.git
cd topdirs
./install.sh
```

O instalador usa ~/.local/bin para o usuário comum e /usr/local/bin quando executado como root. Confira se o destino está no PATH.

Requer Bash 4+ e GNU coreutils. Instale jq para saída JSON; ionice é opcional no modo de prioridade reduzida.

## Uso

```bash
topdirs /home -n 10
topdirs /var -d 3 -t 1G
topdirs / -d 2 --no-nested
topdirs /home --json | jq -r '.[].path'
topdirs /home -g
```

| Opção | Efeito |
| --- | --- |
| `-n, --count N` | Número de resultados (padrão: 20). |
| `-d, --depth N` | Profundidade (padrão: 2). |
| `-X, --cross-mounts` | Incluir outros sistemas de arquivos. |
| `-e, --exclude PATTERN` | Excluir caminho; pode ser repetida. |
| `-t, --threshold SIZE` | Tamanho mínimo (ex.: 500M, 2G). |
| `--no-nested` | Ocultar subpastas de diretórios já listados. |
| `--df-check` | Comparar blocos varridos com o uso do filesystem. |
| `--apparent-size` | Medir tamanho lógico em vez do espaço ocupado. |
| `--json` | Saída estruturada (requer jq). |
| `--no-bar, --no-color, --ascii` | Opções de apresentação. |
| `-g, --gentle` | Prioridade reduzida de CPU e I/O. |
| `-q, --quiet` | Omitir cabeçalho e resumo. |
| `-h, --help; -V, --version` | Ajuda ou versão. |

As opções curtas exigem espaço: `-n 10`, não `-n10`. As longas também aceitam sinal de igual.

## Implementação

- Uma única execução de `du -k -0` e ordenação numérica de registros separados por NUL.
- Nomes com quebra de linha e tabulação são escapados na tabela e preservados no JSON.
- Arquivos com hardlinks são contabilizados uma vez por varredura.
- Exclui /proc, /sys, /dev e /run por padrão e permanece no mesmo filesystem, salvo quando se usa `-X`.
- Apresenta avisos de permissão e falhas de I/O na saída normal.

Por padrão, mede blocos alocados, não o tamanho lógico dos arquivos. Os percentuais são relativos à árvore varrida e podem somar mais de 100% quando pastas-pai e filhas aparecem juntas.

O pipeline `du -h | sort -h | head` lista os menores valores primeiro e não lida corretamente com nomes que contêm quebras de linha. O topdirs ordena números e usa separadores NUL.

## Reproduzir o exemplo

```bash
demo="$(mktemp -d /tmp/topdirs-demo.XXXXXX)"
mkdir -p "$demo"/{archive,cache,logs} "$demo/"$'nome\nquebrado'
dd if=/dev/zero of="$demo/archive/data" bs=1M count=8 status=none
dd if=/dev/zero of="$demo/cache/data" bs=1M count=4 status=none
dd if=/dev/zero of="$demo/logs/data" bs=1M count=2 status=none
dd if=/dev/zero of="$demo/"$'nome\nquebrado'/data bs=1M count=1 status=none
topdirs "$demo" -n 4 -d 1 --no-color --no-bar
```

Use esse diretório de teste para conferir o comportamento sem varrer arquivos do sistema. O diretório temporário fica disponível para inspeção.

## Limitações conhecidas

- `-a/--all` é aceito, mas ainda não inclui arquivos individuais.
- `--df-check` faz sentido quando o alvo é um ponto de montagem. A comparação não garante igualdade exata.
- Arquivos apagados ainda abertos, metadados do filesystem, exclusões, permissões e bind mounts podem provocar diferenças entre `du` e `df`.
- Armazenamento em camadas e copy-on-write requer cuidado na interpretação dos tamanhos.
- Mensagens da interface em português. As chaves JSON não dependem de idioma.

## Desenvolvimento

```bash
bash -n topdirs
./topdirs --version
./topdirs --help
shellcheck topdirs install.sh
```

## Licença

[MIT](LICENSE) — copyright 2026 Glear flame.
