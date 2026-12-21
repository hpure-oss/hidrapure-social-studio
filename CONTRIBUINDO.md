# Como atualizar o Studio

Trabalhe no repositório privado do Hidra Social Studio. Faça a alteração em uma branch curta, descreva sua finalidade no commit e registre a mudança na seção **Em desenvolvimento** do [histórico](CHANGELOG.md). Agrupe mudanças de acervo, documentação e fluxo quando fizerem parte da mesma entrega.

## O que conferir

| Tipo de mudança | Verificação |
| --- | --- |
| Catálogo ou nome de imagem | Conserve o ID de um item existente. Para um item novo, reserve o próximo ID. Confira a variante e o ângulo na fonte, o caminho relativo, o nome canônico e a origem. |
| Taxonomia de referência | Atualize a [ficha da pasta](01-referencias/README.md), os exemplos e a [diretriz do Codex](AGENTS.md) quando o procedimento mudar. Confira o agrupamento e a ordem de um carrossel. |
| Formato, geração ou Canva | Mostre o resultado no tamanho pedido. Confirme se texto e produto são editáveis, se os recortes e a luz fecham no conjunto e se as páginas exportam na ordem. |
| Identidade visual | Consulte a [identidade](02-acervo-produtos/marca/README.md), preserve a procedência das assinaturas oficiais e verifique contraste e leitura em miniatura. |
| Documentação | Abra os links relativos a partir de uma cópia do repositório e confira o começo rápido. |

Sugestões de commit · `docs: explicar catalogação em lote`, `acervo: adicionar vistas laterais da Filter`, `fluxo: revisar área segura de stories`.

Versione as diretrizes, a documentação, o catálogo e os assets de produto ou de marca aprovados para a equipe. Guarde as referências enviadas no chat, os rascunhos e as exportações no workspace de produção. A pasta de entrada e os diretórios de produção ficam fora do fluxo normal de commits.

## Como fechar uma versão

1. Mova as entradas da seção **Em desenvolvimento** para a nova versão no [histórico](CHANGELOG.md).
2. Atualize a versão divulgada no [README](README.md). Use `v1.0.1` para correção, `v1.1.0` para capacidade nova compatível e `v2.0.0` quando a equipe precisar migrar seu uso ou estrutura.
3. Confira a alteração em uma cópia limpa do projeto. Na conta Canva da equipe, registre quais formatos e operações já foram testados quando a versão mexer no fluxo de produção.
4. Depois da revisão, integre na `main`, aplique a tag anotada `vX.Y.Z` ao commit validado e crie a release no GitHub privado com as notas correspondentes.
