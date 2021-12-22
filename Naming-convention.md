# Naming convention for the data and code entities

## General

| Term in code | Disambiguation `RU` | Disambiguation `EN` |
| :-- |:-- | :--|
| drug | вещество | drug, formulation, compound, active substance |
| species _(singular)_ | вид, модельный организм | species, model organism |
| strain | линия организма | strain, breed |
| cohort size | количество организмов в выборке | cohort size, sample size |
| experiment | эксперимент по продлению жизни модельного организма | intervention, treatment |
| intervention | вмешательство, применяемое к организмам в эксперименте (медикаментозное, диета, нагрузка, другое...) | - |
| control group | контрольная группа организмов (над ней не проводилось вмешательства) | - |
| treatment group | группа организмов, над которой проводилось вмешательство | treatment group, experiment group |
| drugs list | список веществ в поисковой выдаче или где-л. еще. Называется так независимо от того, как выглядят элементы списка (например в виде строк таблицы) | a list of substances in the search results or somewhere else. It's named so regardless of how the elements of the list look (for example, they are table rows) |
| species list | список организмов в поисковой выдаче или где-л. еще. Называется так независимо от того, как выглядят элементы списка (например в виде строк таблицы) | a list of species in the search results or somewhere else. It's named so regardless of how the elements of the list look (for example, they are table rows) |

## Angular app
All basic rules are described in official **[Angular coding style guide](https://angular.io/guide/styleguide)**.

### Components
#### Page components
Page component should have a name ending with `Page`. <br>
Name: `ErrorPageComponent` <br>
Component selector: `app-error-page`

### Class constants
You can use uppercase naming: `HELP_PAGE_ROUTES`.

### Enumerated types
Though enum names are often spelled the same way, we recommend to use this spelling: `SomeEnum`

### Interfaces
We don't use `I` notation.

### CSS class names
We use BEM naming convention for CSS class names.

### SCSS variables
#### Colors
`$color-#{color}-#{grade}` <br>
Example: `$color-gray-100`