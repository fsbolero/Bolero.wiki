Bolero provides F# functions to create HTML elements, attributes and event handlers, and also instantiate Blazor components. All of these are defined in the module `Bolero.Html`.

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Elements](#elements)
- [Attributes](#attributes)
- [Event handlers](#event-handlers)
- [Components](#components)
- [NavLink](#navlink)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# Elements

To create an HTML element, just call the function with its name. It takes two arguments: a list of attributes and a list of child elements, and returns a value of type `Node`.

Additionally, the function `text` creates a text node, and `textf` creates a text node using `printf`-style formatting.

```fsharp
let myElement name =
    div [] [
        h1 [] [text "My app"]
        p [] [textf "Hello %s and welcome to my app!" name]
    ]
```

Elements that can't have children, such as `input` or `br`, only take attributes as argument.

```fsharp
let myElement =
    p [] [
        text "First line of the paragraph."
        br []
        text "Second line of the paragraph."
    ]
```

To create a custom element for which there isn't a function, use `elt`.

```fsharp
let myElement =
    elt "data-paragraph" [] [
        text "This is in a <data-paragraph> element."
    ]
```

In addition to representing an HTML node, the type `Node` can also represent a (possibly empty) sequence of nodes. This is done using the `concat` function.

```fsharp
let myElements =
    concat [
        p [text "First paragraph"]
        p [text "Second paragraph"]
    ]
```

`empty` represents an empty sequence of nodes. It can be useful for conditional content.

```fsharp
let myButton (label: option<string>) =
    button [] [
        match label with
        | Some l -> text l
        | None -> empty
    ]
```

# Attributes

Attributes are available in the `attr` submodule.

```fsharp
let myElement =
    p [
        attr.style "color: blue;"
        attr.``class`` "paragraph"
    ] [
        text "Hello and welcome to my app!"
    ]
```

To create a custom attribute for which there isn't a function, use the `=>` operator.

```fsharp
let myElement =
    p ["data-kind" => "paragraph"] [
        text "Hello and welcome to my app!"
    ]
```

# Event handlers

Event handlers are available in the `on` submodule.

```fsharp
let myElement =
    button [on.click (fun _ -> printfn "Clicked!")] [
        text "Click me!"
    ]
```

The argument passed to the callback has type `UIEventArgs` from Blazor. Specific events have corresponding subtypes of `UIEventArgs`: for example, `on.click` uses `UIMouseEventArgs`.

```fsharp
let myElement =
    button [
       on.click (fun e ->
            printfn "Clicked at (%i, %i)" e.ClientX e.ClientY)
    ] [
        text "Click me!"
    ]
```

To create a custom event handler for which there isn't a function, use `on.event`.

```fsharp
let myElement =
    button [
        on.event "customevent" (fun _ -> printfn "Custom event!")
    ] [
        text "Click me!"
    ]
```

# Components

> Note: this section describes how to create and use plain Blazor components. It is recommended to use Elmish components whenever possible; see [Using Elmish](Elmish).

You can create plain Blazor components by inheriting from the `Component` type.

```fsharp
type MyComponent() =
    inherit Component()

    override this.Render() =
        div [] [text "Hello, world!"]
```

To add parameters to the component, use a property with the `Parameter` attribute from namespace `Microsoft.AspNetCore.Blazor`.

```fsharp
type MyComponent() =
    inherit Component()

    [<Parameter>]
    member val Who = "" with get, set

    override this.Render() =
        div [] [text (sprintf "Hello, %s!" this.Who)]
```

To instantiate a Blazor component, use the `comp` function. It is parameterized by the component type, and takes attributes and child nodes as arguments.

```fsharp
let myElement =
    comp<MyComponent> ["Who" => "world"] []
```

# NavLink

The function `navLink` is a helper to create a Blazor `NavLink` component. This component creates an `<a>` tag which dynamically receives the `"active"` CSS class whenever the current page URL matches its own `href`. The match is customized by passing `NavLinkMatch.All` (to only match the full URL path) or `NavLinkMatch.Prefix` (to match any URL that starts with the `navLink`'s `href`).

```fsharp
let myMenu =
    ul [] [
        li [] [navLink NavLinkMatch.All [attr.href "/"] [text "Home"]]
        li [] [navLink NavLinkMatch.Prefix [attr.href "/blog"] [text "Blog"]]
    ]
```
