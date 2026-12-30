# Ciclo de estudos BNB 2027

App de uma página para acompanhar o ciclo de estudos: sessão do dia, cronômetro, erros para refazer, cadernos do TEC e progresso.

Tudo fica em `index.html`, sem dependências nem etapa de build.

## Rodar localmente

```sh
python3 -m http.server 8000
```

Abra http://localhost:8000. Evite abrir o arquivo direto (`file://`), porque o navegador pode perder registros.

## Dados

Os registros ficam no localStorage do navegador, na chave `estudos-bnb-2027`, e não vão para o repositório. Use Ajustes > Exportar backup para guardar uma cópia ou levar os dados para outro aparelho.
