> [!IMPORTANT]
> **This page is a Work in Progress! If you could help us add more information, please do so by submitting a PR.**

# Readability

## Indentation

Use 4 spaces per indentation level.

```
# Correct

change_building_level_in_location = {
    building = building_type:banking_office
    value = 1
    owner = scope:the_welsers
}
```

```
# Wrong

change_building_level_in_location = {
    building = building_type:banking_office
        value = 1
        owner = scope:the_welsers
}
```

## Categorization

Relevant/related script blocks must be separated using clear headers, using hashes (#), and making them distinctive enough to be seen when skimming through a file. Headers cannot be too small, as viewers may miss them, nor can they be too showy or ornate, as this feels out of place.

Correct:
```
############ 1848 Revolutions ###################################
```

Wrong:
```
### 1848 Revolutions ###
```
Wrong:
```
#################################################################
#################################################################
############                  ###################################
############ 1848 Revolutions ###################################
############                  ###################################
#################################################################
#################################################################
```

## Documentation

Non trivial lines/files should include comments, including:

A general comment explaining intention/function

``` # Liberal consciousness from met needs ```

A comment explaining implicit or non-evident variables (e.g. mathematic calculations)

``` # consciousness_multiplier = consciousness_base_value * consciousness_current_value * needs_met_percentage ```

A high-level comment explaining script groups

``` # These scripts calculate Pop consciousness based on their met needs and ideology ```

# Logic

## Rules

No magic numbers (unexplained numeric literals directly inserted into scripts)

```
# GOOD
factor = liberal_consciousness_base_value
```

```
# BAD
factor = 1.5
```

Avoid deeply nested logic when possible\
Break large script blocks into modular blocks

## Performance

Loops, if not implemented properly, can create massive performance hogs, especially if they contain large script blocks. Loops should be justified with a comment.\
Avoid daily updates unless essential

## Naming Conventions

### Variables

  * Only use snake case (lowercase_with_underscores)
  * Names must express their purpose, not their context.
  * Use relevant prefixes for clarity.
  * Variable naming examples:
    ```
    # Good variable names (clear, descriptive, follows standards) ##########
    pop_income_after_taxes
    building_output_multiplier
    literacy_consciousness_modifier
    tariff_price_multiplier

    # Bad variable names (ambiguous, non-descriptive, doesn't follow standards) ##########
    income
    OutMulti
    mod
    VAL
    ```