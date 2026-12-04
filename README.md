# DeliMeals (Flutter)

App de receitas em Flutter. Projeto de estudos de 2023, focado em **navegação**: rotas nomeadas, abas, menu lateral e passagem de dados entre telas.

## Funcionalidades

- **Categorias de receitas** em grade (10 categorias de exemplo).
- **Receitas de cada categoria**, com tempo de preparo, complexidade e custo.
- **Detalhe da receita**, com ingredientes e passos.
- **Favoritos:** marcar com a estrela e ver na aba "Favoritos".
- **Filtros em Configurações:** sem glúten, sem lactose, vegana e vegetariana. As listas passam a mostrar só as receitas que atendem aos filtros.
- **Navegação** por barra inferior (Categorias e Favoritos) e por menu lateral.

## Organização (`lib/`)

- `screens/`: categorias, receitas da categoria, detalhe, favoritos, configurações e abas.
- `components/`: item de categoria, item de receita e menu lateral.
- `models/` e `enums/`: categoria, receita, configurações, complexidade e custo.
- `Data/dummy_data.dart`: dados de exemplo.
- `utils/app_routes.dart`: nomes das rotas.

## Como rodar

```bash
flutter pub get
flutter run
```

Feito com Flutter 3.7 (Dart 2.19). O `pubspec.yaml` pede Dart abaixo de 3.0; num Flutter mais novo, é preciso ajustar o `environment` antes do `pub get`.
