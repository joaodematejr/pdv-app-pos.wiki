# 🎨 Paleta de Cores do Aplicativo

Esta página descreve a paleta de cores utilizada no aplicativo **PDV Firebase Open Source**. As cores foram escolhidas com base nas diretrizes do Material Design, visando boa legibilidade, acessibilidade e uma estética moderna.

---

## 🔵 Cores Primárias (Identidade Visual)

| Nome       | Hex        | Finalidade                         |
|------------|------------|------------------------------------|
| Indigo 500 | `#3F51B5`  | Cor primária principal do app      |
| Indigo 300 | `#7986CB`  | Variação leve para elementos       |

```kotlin
val Indigo500 = Color(0xFF3F51B5)
val Indigo300 = Color(0xFF7986CB)
```

---

## 🟢 Cores Secundárias (Ações e Destaques)

| Nome       | Hex        | Finalidade                                |
|------------|------------|-------------------------------------------|
| Teal 500   | `#009688`  | Ações positivas, botões alternativos      |
| Teal 300   | `#4DB6AC`  | Destaques visuais, ícones de apoio        |

```kotlin
val Teal500 = Color(0xFF009688)
val Teal300 = Color(0xFF4DB6AC)
```

---

## 🔴 Cores de Alerta e Erro

| Nome      | Hex        | Finalidade                         |
|-----------|------------|------------------------------------|
| Red 500   | `#D32F2F`  | Mensagens de erro, campos inválidos |
| Orange 600| `#FFA000`  | Alertas, mensagens de atenção      |

```kotlin
val Red500 = Color(0xFFD32F2F)
val Orange600 = Color(0xFFFFA000)
```

---

## ⚫ Cores Neutras (Fundo e Texto)

| Nome         | Hex        | Finalidade                          |
|--------------|------------|-------------------------------------|
| Branco       | `#FFFFFF`  | Fundo principal                     |
| Cinza Claro  | `#F5F5F5`  | Cards, listas, áreas secundárias    |
| Cinza Médio  | `#757575`  | Texto secundário                    |
| Preto        | `#212121`  | Texto principal, botões escuros     |

```kotlin
val White = Color(0xFFFFFFFF)
val Gray50 = Color(0xFFF5F5F5)
val Gray600 = Color(0xFF757575)
val Black = Color(0xFF212121)
```

---

## 🌓 Suporte ao Modo Escuro

O tema do aplicativo pode ser adaptado facilmente para o modo escuro. Certifique-se de criar versões equivalentes dessas cores com bom contraste e legibilidade no modo escuro.

---

## ✅ Boas Práticas

- Evite exagero de cores. Mantenha o foco na funcionalidade.
- Teste acessibilidade (contraste mínimo AA/AAA).
- Use cores consistentes para feedback visual (sucesso, erro, alerta).