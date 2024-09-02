# discord_emoji (discord-emoji)

## Table of Contents

- [Installation](#installation)

## Installation

Node.js NPM Registry: `https://www.npmjs.com/package/discord-emoji` `npm install discord-emoji`

Deno HTTP Path: `https://raw.githubusercontent.com/amethyst-studio/discord_emoji/main/mod.ts`

Deno Registry Path: `https://deno.land/x/discord_emoji/mod.ts`

#### Deno

```ts
import * as dismoji from 'https://deno.land/x/discord_emoji/mod.ts';
```

#### Node

```js
const dismoji = require('discord-emoji');
```

#### API

```ts
assertEquals(dismoji.people.grinning, '😀');
assertEquals(dismoji.nature.dog, '🐶');
assertEquals(dismoji.food.hamburger, '🍔');
assertEquals(dismoji.activity.basketball, '🏀');
assertEquals(dismoji.travel.airplane, '✈️');
assertEquals(dismoji.objects.watch, '⌚');
assertEquals(dismoji.symbols.eight_pointed_black_star, '✴️');
assertEquals(dismoji.flags.flag_us, '🇺🇸');
```
