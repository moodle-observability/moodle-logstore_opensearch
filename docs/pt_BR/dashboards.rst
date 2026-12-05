Painéis
=======

O ``tool_opensearch`` traz os painéis deste data stream na pasta ``examples/``: **Moodle - log query** e **Moodle - log overview** para o OpenSearch Dashboards, e **Moodle - log (tool_opensearch)** para o Grafana. Eles leem ``*-logstore*`` e filtram pelos mesmos critérios do relatório de logs do Moodle (site, curso, usuário, período, atividade, ações, origem e evento). Veja a `página Painéis do tool_opensearch <https://moodle-observability.github.io/moodle-tool_opensearch/pt_BR/dashboards.html>`_.

Eles foram conferidos com os documentos deste log store: os nomes dos campos são as colunas do log padrão, como os painéis esperam.

Statements xAPI
---------------

O painel **Moodle - learning (xAPI)** vem na pasta ``examples/`` deste plugin, para o OpenSearch Dashboards (``examples/opensearch-dashboards/moodle-xapi.ndjson``) e para o Grafana (``examples/grafana/dashboards/moodle-xapi.json``). Ele lê ``*-xapi*`` e mostra statements e aprendizes ativos, engajamento por verbo, o funil e o desempenho por atividade, a distribuição de notas, sucesso e cursos. Como importar: :doc:`modes`.
