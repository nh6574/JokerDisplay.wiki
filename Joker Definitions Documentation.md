# Definition Documentation

A definition is a table that can be composed of the following values (all of them optional)

`text`: (table) The main text of the Joker.

`text_config`: (table) Default configuration for `text`.

`reminder_text`: (table) Reminder text below the main text.

`reminder_text_config`: (table) Default configuration for `reminder_text`.

`extra`: (table) Extra text on top of the main text.

`extra_config`: (table) Default configuration for all `extra` rows.

`calc_function`: (function) This function gets called every time the display updates.

`style_function`: (function) This function is used to change attributes for the different text lines.

`retrigger_function`: (function) This function is used to calculate playing card retriggers caused by the Joker.

`retrigger_joker_function`: (function) This function is used to calculate other Joker retriggers caused by the Joker.

`mod_function`: (function) This function is used to add extra modifiers to other Jokers.

`scoring_function`: (function) This function is used to check if the Joker is causing a playing card in the played hand to be counted even if it's not in a valid poker hand (i.e. for Splash).

`get_blueprint_joker`: (function) This function is used to calculate the Joker to copy for Blueprint-like Jokers.

## Text Objects

The fields `text`, `reminder_text` and `extra` are defined using text object tables. These objects will be displayed from left to right in that row, and you can combine any of them in any order.

### Static Text

Static text is defined as follows:

```lua
{ text = "Text Here" }
```

You can change the colour and scale of it too.

```lua
{ 
    text = "Text Here", 
    colour = G.C.RED 
}
```

```lua
{
    text = "Text Here", 
    scale = 0.3 
}
```

```lua
{ 
    text = "Text Here", 
    colour = G.C.RED, 
    scale = 0.3 
}
```

Check the main Balatro code for color definitions.

For scale consistency use `0.4` for normal-sized text, `0.35` for smaller text and `0.3` for the smallest.

If you're using localization, don't use `localize()` in this field as it will always load the English translation independent of what the player has set. Use reference values instead.

### Reference value

You can have the text change when some in-game valuable changes by pointing it at a table value.

```lua
{ 
    ref_table = "MyMod.important_values", 
    ref_value = "text_value"
}
```

`ref_table` is the table that holds `ref_value`.

`card` is a special `ref_table` keyword that looks for this Joker.

```lua
{ 
    ref_table = "card.ability.extra", 
    ref_value = "x_mult"
}
```

This mod also adds a table under `card.joker_display_values` you can use to save values for this mod when using `calc_function`.

```lua
{ 
    ref_table = "card.joker_display_values", 
    ref_value = "x_mult"
}
```

You can also change colour and scale.

```lua
{ 
    ref_table = "card.joker_display_values", 
    ref_value = "x_mult",
    colour = G.C.GREEN, 
    scale = 0.3 
}
```

It's recommended that numerical values are stored in their own `ref_value` variable, as JokerDisplay does formatting on numbers automatically.

#### Retrigger type

If your Joker's numerical `ref_value` can retrigger multiple times, you can add an extra field called `retrigger_type` to specify how that value interacts with retriggering. For example, if your Joker that adds +4 mult gets retriggered twice, the display will show "+12" just by adding `retrigger_type = "mult"`.

There are no abilities in vanilla Balatro that retrigger Jokers, but you can look at the [Cryptid mod support](github.com/MathIsFun0/Cryptid) for more examples.

```lua
{ 
    ref_table = "card.joker_display_values", 
    ref_value = "x_mult",
    retrigger_type = "exp"
}
```

The types are as follows:

* `"add"` or `"+"`: Add the extra triggers to the base number.
* `"mult"`, `"multiply"` or `"*"`: Multiplies the base number by the number of total triggers. Use this for mult, chips, dollars or counters.
* `"exp"`, `"exponentiate"` or `"^"`: Exponentiates the base number by the number of total triggers. Use this for Xmult or Xchips.

You can also specify a function instead:

```lua
-- From Cryptid's exponential mult Jokers
{ 
    ref_table = "card.joker_display_values",
    ref_value = "e_mult",
    retrigger_type = function (base_number, triggers)
        local num = base_number
        for i=1, triggers-1 do
            num = num ^ base_number
        end
        return num
    end
}
```

### Dynatext

You can use a Dynatext object by passing the configuration to `dynatext`.

```lua
-- From Misprint
{
    dynatext = {
        string = (
            function()
                local r_mult = {}
                for i = G.P_CENTERS["j_misprint"].config.extra.min, G.P_CENTERS["j_misprint"].config.extra.max do
                    r_mult[#r_mult + 1] = tostring(i)
                end
                return r_mult
            end
        )(),
        colours = { G.C.MULT },
        pop_in_rate = 9999999,
        silent = true,
        random_element = true,
        pop_delay = 0.5,
        scale = 0.4,
        min_cycle_time = 0
    }
}
```

Please check the main Balatro code for more information on Dynatext.

### Border

You can create a border object using `border_nodes` to display Xmult or anything similar. Inside this table, you can use any of the previous definitions.

```lua
{
    border_nodes = {
        { text = "X" },
        { ref_table = "card.ability", ref_value = "x_mult" }
    }
}
```

By default the color of the border is `G.C.XMULT`, but you can specify another color by using `border_colour`.

```lua
{
    border_nodes = {
        { text = "X" },
        { ref_table = "card.ability", ref_value = "x_chips" }
    },
    border_colour = G.C.CHIPS
}
```

## Field Specifications

### `text`

This is the main text of the Joker. For consistency use this field for modifiers (chips, mult, Xmult, dollars) and keep any other values or text on other lines.

```lua
text =  {
    { 
        text = "+", 
        colour = G.C.CHIPS 
    },
    { 
        ref_table = "card.joker_display_values", 
        ref_value = "chips", 
        colour = G.C.CHIPS 
    }
}
```

The default `colour` for this row is `G.C.UI.TEXT_LIGHT` and the default `scale` is `0.4`.

### `text_config`

Use `text_config` to change the default colour and scale values for text.

```lua
text_config = {
    colour = G.C.MULT,
    scale = 0.35
}
```

For example, you can write the previous `text` code like this.

```lua
{
    text =  {
        { 
            text = "+"
        },
        { 
            ref_table = "card.joker_display_values", 
            ref_value = "chips"
        }
    },
    text_config = {
        colour = G.C.CHIPS
    }
}
```

### `reminder_text`

Use this for any reminder text for the Joker's ability.

```lua
reminder_text = {
    { text = "(Every Round)" }
}
```

The default `colour` for this row is `G.C.UI.TEXT_INACTIVE` and the default `scale` is `0.3`.

### `reminder_text_config`

Same as `text_config`.

### `extra`

Extra lines of text. These will be displayed from bottom to top. Vanilla definitions use this only for odds.

```lua
{
    extra =  {
        {
            { 
                text = "Extra Line 1"
            }
        },
        {
            { 
                text = "Extra ",
                colour = G.C.RED
            },
            { 
                text = "Line ",
                colour = G.C.GREEN
            },
            { 
                text = "2"
            }
        },
        {
            {
                border_nodes = {
                    { text = "Extra Line 3" },
                }
            }
        },
    }
}
```

The default `colour` for these rows is `G.C.UI.TEXT_LIGHT` and the default `scale` is `0.4`.

### `extra_config`

Same as `text_config`. Keep in mind that these values affect all rows in extra.

### `calc_function`

This function gets called every time the display updates. Use this to calculate values that are not saved anywhere else or values that depend on the hand being played/highlighted.

* **Arguments**:

  * `card`: The Joker being calculated.

```lua
-- Greedy/Lusty/Wrathful/Gluttonous Joker
-- Checks how many cards of a certain suit are in hand
calc_function = function(card)
    local mult = 0
    local hand = next(G.play.cards) and G.play.cards or G.hand.highlighted
    local text, _, scoring_hand = JokerDisplay.evaluate_hand(hand)
    for k, v in pairs(scoring_hand) do
        if v:is_suit(card.ability.extra.suit) then
            mult = mult +
                card.ability.extra.s_mult *
                JokerDisplay.calculate_card_triggers(v, not (text == 'Unknown') and scoring_hand or nil)
        end
    end
    card.joker_display_values.mult = mult
end
```

Plese check [display_definitions.lua](https://github.com/nh6574/JokerDisplay/blob/main/display_definitions.lua) for more examples and Helper Functions section of [JokerDisplay.lua](https://github.com/nh6574/JokerDisplay/blob/main/JokerDisplay.lua) for some useful functions.

### `style_function`

This function is used to change attributes of the different text lines (mainly colour and style).

* **Arguments**:

  * `card`: The Joker being calculated.

  * `text`: Main text object.

  * `reminder_text`: Reminder text object.

  * `extra`: Extra text object.

* **Returns**:

  * `recalculate`: (boolean) If the display alignments should be recalculated. (Set to true if you're changing scale)

```lua
-- Sixth Sense
-- Changes text colour if it's active.
style_function = function(card, text, reminder_text, extra)
    if text and text.children[1] then 
    -- Make sure to check if the children exists or it will crash
        text.children[1].config.colour = card.joker_display_values.active and G.C.SECONDARY_SET.Spectral or
            G.C.UI.TEXT_INACTIVE
    end
    return false
end
```

The children of `text` and `reminder_text` are the different text objects.

So if you have something like this:

```lua
text =  {
    { 
        text = "1" 
    },
    { 
        text = "2" 
    },
    {
        border_nodes = {
            { text = "3" },
            { text = "4" },
        } 
    },
    { 
        text = "5" 
    },
}
```

You can access `2` with `text.children[2]` and `5` with `text.children[4]`.

Objects inside borders are children of children, so you can access `4` with `text.children[3].children[2]`.

Objects inside `extra` are the same, but keep in mind that each object is a children of a row, similar to above with `border_nodes`.

### `retrigger_function`

This function is used to calculate playing card retriggers caused by the Joker.

* **Arguments**:

  * `playing_card`: The Playing Card being calculated. (Will not be debuffed)

  * `scoring_hand`: The hand being (or about to be) scored. `nil` if poker hand is unknown (i.e. there are facedowns)

  * `held_in_hand`: If the card is held in hand and not being played, as a boolean.

  * `joker_card`: The Joker Card that's causing the retriggers. (Will not be debuffed)

* **Returns**:

  * `extra_triggers`: Amount to extra triggers for that card (or 0 if none).

```lua
-- Sock and Buskin
-- Retriggers once (per trigger) if it's a face card.
retrigger_function = function(playing_card, scoring_hand, held_in_hand, joker_card)
    if held_in_hand then return 0 end
    return playing_card:is_face() and JokerDisplay.calculate_joker_triggers(joker_card) or 0
end
```

### `retrigger_joker_function`

This function is used to calculate other Joker retriggers caused by the Joker.

* **Arguments**:

  * `card`: The Joker being calculated. (Will not be debuffed)

  * `retrigger_joker`: The Joker Card that's causing the retriggers. (Will not be debuffed)

* **Returns**:

  * `extra_triggers`: Amount to extra triggers for that card (or 0 if none).

```lua
-- Cryptid's Chad
-- Retriggers leftmost Joker twice.
retrigger_joker_function = function (card, retrigger_joker)
    return card ~= retrigger_joker and G.jokers.cards[1] == card and
        retrigger_joker.ability.extra.retriggers or 0
end
```

### `mod_function`

This function is used to add extra modifiers to other Jokers. I.e. extra chips, Xchips, mult, Xmult, ^mult or dollars.

* **Arguments**:

  * `card`: The Joker being calculated

  * `mod_joker`: The Joker that applies the modifier

* **Returns**:

  * `modifiers`: Modifiers to be added. Modifiers can be `chips`, `x_chips`, `mult`, `x_mult`, `e_mult` and/or `dollars`. You can return multiple.

```lua
-- Baseball Card
-- Adds Xmult if Joker is Uncommon
mod_function = function(card, mod_joker)
    return { x_mult = (card.config.center.rarity == 2 and 
    mod_joker.ability.extra ^ JokerDisplay.calculate_joker_triggers(mod_joker) or nil) }
end
```

### `scoring_function`

This function is used to check if the Joker is causing a playing card in the played hand to be counted even if it's not in a valid poker hand (i.e. for Splash).

* **Arguments**:

  * `playing_card`: The Playing Card being calculated. (Will not be debuffed)

  * `scoring_hand`: The hand being (or about to be) scored.

  * `joker_card`: The Joker Card that's causing the retriggers. (Will not be debuffed)

* **Returns**:

  * `is_counted`: `true` if the playing card should be counted.

```lua
-- Splash
-- Counts all cards in scoring.
scoring_function = function(playing_card, scoring_hand, joker_card)
    return true
end
```

### `get_blueprint_joker`

This function is used to calculate the Joker to copy for Blueprint-like Jokers.

* **Arguments**:

  * `card`: This Joker.

* **Returns**:

  * `copied_joker`: The Joker card to copy. nil if none.

```lua
-- Blueprint
-- Copies the Joker to the right of itself
get_blueprint_joker = function (card)
    for i = 1, #G.jokers.cards do
        if G.jokers.cards[i] == card then
            return G.jokers.cards[i + 1]
        end
    end
    return nil
end
```
