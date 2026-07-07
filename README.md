# webcmd-plugin-instacart

Instacart marketplace commands for Webcmd.

## Install

```bash
webcmd plugin install github:rishabhraj36/webcmd-plugin-instacart
```

## Commands

| Command | Description |
|---------|-------------|
| `instacart stores` | Visible nearby stores from the public marketplace page |
| `instacart storefront <retailer>` | Visible product cards from a retailer storefront |
| `instacart categories <retailer>` | Visible collection links for a retailer |
| `instacart collection <retailer> <collection>` | Visible product cards from a retailer collection |
| `instacart product <product>` | Visible product detail by product URL or id |

## Examples

```bash
webcmd instacart stores --limit 5
webcmd instacart storefront sprouts --limit 5
webcmd instacart categories sprouts --limit 5
webcmd instacart collection sprouts produce --limit 5
webcmd instacart product 16616932 --retailer sprouts
```
