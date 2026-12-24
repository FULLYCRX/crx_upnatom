# I_AM_FULLYCRX/fullcrxstiano_7: Up-n-Atom Job (`crx_upnatom`)

## Requirements
* [ox_lib](https://github.com/overextended/ox)

ESX, QBCore, and QBox are supported via the included bridge along with `ox_inventory` and `qb-inventory`.

---

## Job Configuration

### QBCore (`@qb-core/shared/jobs.lua`) & QBox (`@qbx_core/shared/jobs.lua`)
ESX users will need to add the `upnatom` job and grades to their database manually.

```lua
['upnatom'] = {
    label = 'Up-n-Atom Burger',
    defaultDuty = true,
    offDutyPay = false,
    grades = {
        ['0'] = { name = 'Trainee', payment = 50 },
        ['1'] = { name = 'Employee', payment = 75 },
        ['2'] = { name = 'Grill Cook', payment = 100 },
        ['3'] = { name = 'Manager', payment = 125 },
        ['4'] = { name = 'Owner', isboss = true, payment = 150 },
    },
},
```

---

## Inventory Setup

### For `qb-inventory` users (`@qb-core/shared/items.lua`)
```lua
-- Finished Food & Drinks
['upnatom-tripleburger']     = { ['name'] = 'upnatom-tripleburger',     ['label'] = 'Triple Burger',            ['weight'] = 300,  ['type'] = 'item', ['image'] = 'upnatom_tripleburger.png',     ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Three juicy beef patties stacked fresh.' },
['upnatom-triplecheesemelt'] = { ['name'] = 'upnatom-triplecheesemelt', ['label'] = 'Bacon Triple Cheese Melt', ['weight'] = 350,  ['type'] = 'item', ['image'] = 'upnatom_triplecheesemelt.png', ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Triple beef, melted cheese, and crispy bacon.' },
['upnatom-dog']              = { ['name'] = 'upnatom-dog',              ['label'] = 'Hot Dog',                  ['weight'] = 200,  ['type'] = 'item', ['image'] = 'upnatom_dog.png',              ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'A classic Up-n-Atom hot dog.' },
['upnatom-chilidog']         = { ['name'] = 'upnatom-chilidog',         ['label'] = 'Chili Dog',                ['weight'] = 250,  ['type'] = 'item', ['image'] = 'upnatom_chilidog.png',         ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'A hot dog smothered in savory chili.' },
['upnatom-fries']            = { ['name'] = 'upnatom-fries',            ['label'] = 'French Fries',             ['weight'] = 125,  ['type'] = 'item', ['image'] = 'upnatom_fries.png',            ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Crispy golden french fries.' },
['upnatom-nuggets']          = { ['name'] = 'upnatom-nuggets',          ['label'] = 'Chicken Nuggets',          ['weight'] = 150,  ['type'] = 'item', ['image'] = 'upnatom_nuggets.png',          ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Bite-sized crispy chicken nuggets.' },
['upnatom-ecola']            = { ['name'] = 'upnatom-ecola',            ['label'] = 'Up-n-Atom eCola',          ['weight'] = 125,  ['type'] = 'item', ['image'] = 'upnatom_ecola.png',            ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An ice-cold fountain eCola.' },
['upnatom-sprunk']           = { ['name'] = 'upnatom-sprunk',           ['label'] = 'Up-n-Atom Sprunk',         ['weight'] = 125,  ['type'] = 'item', ['image'] = 'upnatom_sprunk.png',           ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'The essence of life, served cold.' },
['upnatom-mshake']           = { ['name'] = 'upnatom-mshake',           ['label'] = 'Up-n-Atom Milkshake',      ['weight'] = 150,  ['type'] = 'item', ['image'] = 'upnatom_mshake.png',           ['unique'] = false, ['useable'] = true,  ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Hand-spun creamy milkshake.' },

-- Ingredients
['burger-bun']               = { ['name'] = 'burger-bun',               ['label'] = 'Bun',                      ['weight'] = 125,  ['type'] = 'item', ['image'] = 'bs_bun.png',                   ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['burger-raw']               = { ['name'] = 'burger-raw',               ['label'] = 'Raw Patty',                ['weight'] = 125,  ['type'] = 'item', ['image'] = 'bs_patty_raw.png',             ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['burger-lettuce']           = { ['name'] = 'burger-lettuce',           ['label'] = 'Lettuce',                  ['weight'] = 125,  ['type'] = 'item', ['image'] = 'bs_lettuce.png',               ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['burger-tomato']            = { ['name'] = 'burger-tomato',            ['label'] = 'Tomato',                   ['weight'] = 125,  ['type'] = 'item', ['image'] = 'bs_tomato.png',                ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['burger-cheese']            = { ['name'] = 'burger-cheese',            ['label'] = 'Cheese Slice',             ['weight'] = 100,  ['type'] = 'item', ['image'] = 'burger_cheese.png',            ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['burger-bacon']             = { ['name'] = 'burger-bacon',             ['label'] = 'Raw Bacon',                ['weight'] = 100,  ['type'] = 'item', ['image'] = 'burger_bacon.png',             ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['upnatom-sausage']          = { ['name'] = 'upnatom-sausage',          ['label'] = 'Raw Sausage',              ['weight'] = 125,  ['type'] = 'item', ['image'] = 'upnatom_sausage.png',          ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['upnatom-hotdogbun']        = { ['name'] = 'upnatom-hotdogbun',        ['label'] = 'Hot Dog Bun',              ['weight'] = 100,  ['type'] = 'item', ['image'] = 'upnatom_hotdogbun.png',        ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['upnatom-chili']            = { ['name'] = 'upnatom-chili',            ['label'] = 'Chili Sauce',              ['weight'] = 125,  ['type'] = 'item', ['image'] = 'upnatom_chili.png',            ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['upnatom-potato']           = { ['name'] = 'upnatom-potato',           ['label'] = 'Bag of Potatoes',          ['weight'] = 1500, ['type'] = 'item', ['image'] = 'bs_potato.png',                ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['upnatom-rawnuggets']       = { ['name'] = 'upnatom-rawnuggets',       ['label'] = 'Raw Nuggets',              ['weight'] = 150,  ['type'] = 'item', ['image'] = 'upnatom_rawnuggets.png',       ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['upnatom-ecolasyrup']       = { ['name'] = 'upnatom-ecolasyrup',       ['label'] = 'eCola Syrup',              ['weight'] = 125,  ['type'] = 'item', ['image'] = 'upnatom_ecolasyrup.png',       ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['upnatom-sprunksyrup']      = { ['name'] = 'upnatom-sprunksyrup',      ['label'] = 'Sprunk Syrup',             ['weight'] = 125,  ['type'] = 'item', ['image'] = 'upnatom_sprunksyrup.png',      ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
['upnatom-mshakeformula']    = { ['name'] = 'upnatom-mshakeformula',    ['label'] = 'Milkshake Formula',        ['weight'] = 125,  ['type'] = 'item', ['image'] = 'bs_ingredients_icecream.png',  ['unique'] = false, ['useable'] = false, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An Ingredient' },
```

---

### For `ox_inventory` users (`@ox_inventory/data/items.lua`)
```lua
    -- Finished Food & Drinks
    ['upnatom-tripleburger'] = {
        label = 'Triple Burger',
        weight = 300,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'Three juicy beef patties stacked fresh.',
        client = {
            image = 'upnatom_tripleburger.png',
            status = { hunger = 250000 },
            anim = 'eating',
            prop = 'burger',
            usetime = 2500,
            notification = 'You ate a Triple Burger'
        },
        server = {
            export = 'crx_upnatom.upnatom-tripleburger',
        }
    },

    ['upnatom-triplecheesemelt'] = {
        label = 'Bacon Triple Cheese Melt',
        weight = 350,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'Triple beef, melted cheese, and crispy bacon.',
        client = {
            image = 'upnatom_triplecheesemelt.png',
            status = { hunger = 300000 },
            anim = 'eating',
            prop = 'burger',
            usetime = 2500,
            notification = 'You ate a Bacon Triple Cheese Melt'
        },
        server = {
            export = 'crx_upnatom.upnatom-triplecheesemelt',
        }
    },

    ['upnatom-dog'] = {
        label = 'Hot Dog',
        weight = 200,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'A classic Up-n-Atom hot dog.',
        client = {
            image = 'upnatom_dog.png',
            status = { hunger = 200000 },
            anim = 'eating',
            prop = 'burger',
            usetime = 2500,
            notification = 'You ate a Hot Dog'
        },
        server = {
            export = 'crx_upnatom.upnatom-dog',
        }
    },

    ['upnatom-chilidog'] = {
        label = 'Chili Dog',
        weight = 250,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'A hot dog smothered in savory chili.',
        client = {
            image = 'upnatom_chilidog.png',
            status = { hunger = 225000 },
            anim = 'eating',
            prop = 'burger',
            usetime = 2500,
            notification = 'You ate a Chili Dog'
        },
        server = {
            export = 'crx_upnatom.upnatom-chilidog',
        }
    },

    ['upnatom-fries'] = {
        label = 'French Fries',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'Crispy golden french fries.',
        client = {
            image = 'upnatom_fries.png',
        },
        server = {
            export = 'crx_upnatom.upnatom-fries',
        }
    },

    ['upnatom-nuggets'] = {
        label = 'Chicken Nuggets',
        weight = 150,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'Bite-sized crispy chicken nuggets.',
        client = {
            image = 'upnatom_nuggets.png',
        },
        server = {
            export = 'crx_upnatom.upnatom-nuggets',
        }
    },

    ['upnatom-ecola'] = {
        label = 'Up-n-Atom eCola',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'An ice-cold fountain eCola.',
        client = {
            image = 'upnatom_ecola.png',
            status = { thirst = 200000 },
            anim = { dict = 'mp_player_intdrink', clip = 'loop_bottle' },
            prop = { model = `prop_ld_flow_bottle`, pos = vec3(0.03, 0.03, 0.02), rot = vec3(0.0, 0.0, -1.5) },
            usetime = 2500,
            cancel = true,
            notification = 'You drank an ice-cold eCola'
        },
        server = {
            export = 'crx_upnatom.upnatom-ecola',
        }
    },

    ['upnatom-sprunk'] = {
        label = 'Up-n-Atom Sprunk',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'The essence of life, served cold.',
        client = {
            image = 'upnatom_sprunk.png',
            status = { thirst = 200000 },
            anim = { dict = 'mp_player_intdrink', clip = 'loop_bottle' },
            prop = { model = `prop_ld_flow_bottle`, pos = vec3(0.03, 0.03, 0.02), rot = vec3(0.0, 0.0, -1.5) },
            usetime = 2500,
            cancel = true,
            notification = 'You drank a cold Sprunk'
        },
        server = {
            export = 'crx_upnatom.upnatom-sprunk',
        }
    },

    ['upnatom-mshake'] = {
        label = 'Up-n-Atom Milkshake',
        weight = 150,
        stack = true,
        close = true,
        consume = 0,
        decay = true,
        degrade = 5760,
        description = 'Hand-scooped for you!',
        client = {
            image = 'upnatom_mshake.png',
            status = { thirst = 225000 },
            anim = { dict = 'mp_player_intdrink', clip = 'loop_bottle' },
            prop = { model = `prop_ld_flow_bottle`, pos = vec3(0.03, 0.03, 0.02), rot = vec3(0.0, 0.0, -1.5) },
            usetime = 2500,
            cancel = true,
            notification = 'You drank a creamy Milkshake'
        },
        server = {
            export = 'crx_upnatom.upnatom-mshake',
        }
    },

    -- Ingredients
    ['burger-bun'] = {
        label = 'Bun',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'bs_bun.png' }
    },

    ['burger-raw'] = {
        label = 'Raw Patty',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'bs_patty_raw.png' }
    },

    ['burger-lettuce'] = {
        label = 'Lettuce',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'bs_lettuce.png' }
    },

    ['burger-tomato'] = {
        label = 'Tomato',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'bs_tomato.png' }
    },

    ['burger-cheese'] = {
        label = 'Cheese Slice',
        weight = 100,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'burger_cheese.png' }
    },

    ['burger-bacon'] = {
        label = 'Raw Bacon',
        weight = 100,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'burger_bacon.png' }
    },

    ['upnatom-sausage'] = {
        label = 'Raw Sausage',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'upnatom_sausage.png' }
    },

    ['upnatom-hotdogbun'] = {
        label = 'Hot Dog Bun',
        weight = 100,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'upnatom_hotdogbun.png' }
    },

    ['upnatom-chili'] = {
        label = 'Chili Sauce',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'upnatom_chili.png' }
    },

    ['upnatom-potato'] = {
        label = 'Bag of Potatoes',
        weight = 1500,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'bs_potato.png' }
    },

    ['upnatom-rawnuggets'] = {
        label = 'Raw Nuggets',
        weight = 150,
        stack = true,
        close = true,
        consume = 0,
        description = 'An Ingredient',
        client = { image = 'upnatom_rawnuggets.png' }
    },

    ['upnatom-ecolasyrup'] = {
        label = 'eCola Syrup',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        degrade = 5760,
        description = 'An Ingredient',
        client = { image = 'upnatom_ecolasyrup.png' }
    },

    ['upnatom-sprunksyrup'] = {
        label = 'Sprunk Syrup',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        degrade = 5760,
        description = 'An Ingredient',
        client = { image = 'upnatom_sprunksyrup.png' }
    },

    ['upnatom-mshakeformula'] = {
        label = 'Milkshake Formula',
        weight = 125,
        stack = true,
        close = true,
        consume = 0,
        degrade = 5760,
        description = 'An Ingredient',
        client = { image = 'bs_ingredients_icecream.png' }
    },
