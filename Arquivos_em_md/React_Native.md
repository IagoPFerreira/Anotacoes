# React Native

`React Native` é um `framework open source` que permite desenvolver aplicações mobile usando apenas `JavaScript` ou `TypeScript`.

## Views

`Views` são os blocos básicos de construção de uma aplicação `React Native`. Uma `View` é um container flexível que pode conter outros componentes e `views`. As `views` são usadas para formatar e estilizar o conteúdo.

No desenvolvimento `Android` é comum escrever as `views` com `Kotlin` ou `Java` e no desenvolvimento `iOS` com `Swift` ou `Objective-C`. Com `React Native`, não são utilizadas essas linguagens, mas sim `JavaScript` e `React`.

Uma `View` corresponde a uma `div` no `HTML`.

## Componentes

Assim como o `React`, o `React Native` utiliza de componentes para montar a interface do usuário. Os componentes do `React Native` são escritos em `JavaScript` e não em `HTML`. O `React Native` possui componentes nativos e componentes personalizados. Sendo alguns deles:

| Componente React Native | Android | iOS | Web | Descrição |
| ------ | ------ | ------ | ------ | ------ |
| `<View>` | `<ViewGroup>` | `<UIView>` | `<div>` | Container flexível que pode conter outros componentes e views |
| `<Text>` | `<TextView>` | `<UILabel>` | `<p>` | Exibe um texto |
| `<Image>` | `<ImageView>` | `<UIImageView>` | `<img>` | Exibe uma imagem |
| `<TextInput>` | `<EditText>` | `<UITextField>` | `<input>` | Permite a entrada de texto |
| `<ScrollView>` | `<ScrollView>` | `<UIScrollView>` | `<div>` | Permite a rolagem de conteúdo |
| `<StyleSheet>` | `<StyleSheet>` | `<StyleSheet>` | `<style>` | Permite a estilização de componentes |
| `<Button>` | `<Button>` | `<UIButton>` | `<button>` | Exibe um botão |
| `<TouchableHighlight>` | `<TouchableHighlight>` | `<UIButton>` | `<button>` | Exibe um botão com efeito de destaque |
| `<TouchableOpacity>` | `<TouchableOpacity>` | `<UIButton>` | `<button>` | Exibe um botão com efeito de opacidade |
| `<TouchableWithoutFeedback>` | `<TouchableWithoutFeedback>` | `<UIButton>` | `<button>` | Exibe um botão sem efeito de feedback |
| `<FlatList>` | `<RecyclerView>` | `<UITableView>` | `<ul>` | Exibe uma lista de itens |
| `<SectionList>` | `<RecyclerView>` | `<UITableView>` | `<ul>` | Exibe uma lista de itens com cabeçalhos e rodapés |
