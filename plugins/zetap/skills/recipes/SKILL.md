---
name: recipes
description: "Builds and runs a zetap recipe site: creates the site or picks an existing one, sets the name and bio on its page, turns the creator's notes into recipes with ingredients and steps, fixes recipes, adds photos, publishes changes and writes articles. Use when the user wants a recipe site or a page behind the bio link, a second site in another language, or wants to add, change, illustrate or publish a recipe or write an article or a checklist."
---

# Recipe site, recipes and articles

## The site

1. `list_sites`. If the user already has a site, work with it and pass its siteId from then on. Create a new one only when the user wants a separate site, for example one in another language: ask for the name people should see and the language (Russian or English), then `site_create` and keep the siteId it returns.
2. The page: draft one or two sentences about what the creator cooks and for whom, in the language of the site. Show the name and the bio and wait for a yes, then `page_update` with `displayName` and `bio` in one call.
3. `kb_list_articles` shows what is already on the site.

## Add a recipe

1. `recipe_search` with the recipe's name or main ingredient. If a similar recipe exists, show it and ask whether to change it instead.
2. Turn the user's notes into a draft: the title, two or three sentences of introduction, ingredient sections with amounts and units, steps grouped into stages, and the servings and time if the user gave them. Keep the user's own wording and facts; do not add amounts or times they did not write. Show the draft and wait for a yes.
3. `recipe_create` with the agreed fields, one call per recipe. Give each ingredient by name in `ingredientName`; the site finds or creates it.
4. A photo from a link: `media_upload_from_url`, then pass its url as `coverImage`. A photo on the user's phone: `media_upload_link` gives a page to upload it, and `media_upload_status` returns the file once it is there.

## Change a recipe

1. `recipe_get` reads the recipe in full.
2. `recipe_update` with only the fields that change, all in one call. Ingredients and instructions are replaced as a whole, so send the full sections, and carry over each step's images and videos from `recipe_get`.
3. The change lands in the draft. Ask whether to publish it now, then `recipe_publish`: it also publishes anything else saved in the draft.

## Articles

`article_create` for a post or a checklist in markdown; `showOnSite` true lists it on the site, otherwise it is reachable only by its link. `article_update` changes it, and `article_delete` removes it after the user confirms.

## Report

The titles, links and status of what was created or changed: published, or saved in the draft.
