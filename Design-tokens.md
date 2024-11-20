[Figma plugin](https://www.figma.com/community/plugin/888356646278934516/design-tokens)

[Tokens Studio for Figma documentation](https://docs.tokens.studio/)

# Github workflow to convert Figma design tokens to SCSS variables

## **Purpose**

This documentation is intended for developers and designers who work with design tokens in Figma. It describes how Github workflow works and what steps take place within the process of generating SCSS variables from Figma design tokens.


## **Overview**

The process of automation of design tokens from Figma to Storybook allows:

- Keep styles in Figma and Storybook consistent.

- Ensure consistency of tokens without manual intervention.

- Increase the efficiency and speed of the design and development workflows.


## **Requirements**

- Admin access to the Design system Github repository <https://github.com/undp/design-system> 


## **Github workflow (Generate scss vars from Figma design tokens):**

Figma Design tokens studio, configured according to [this guidance](https://docs.google.com/document/d/1C3zFyr4nfvt3oklBWXPfLQdB7sbo89osp0-mmfBVBf4/edit), pushes changes into the branch [`update-figma-tokens`](https://github.com/undp/design-system/tree/update-figma-tokens) and triggers  [Generate scss vars from figma tokens](https://github.com/undp/design-system/actions/workflows/build-figma-tokens.yml) workflow. It refactors incoming JSON, converts it to SCSS and creates (or updates) Pull Request to the `develop` branch. 

Breakdown of workflow steps:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdsm8rF8Kl8S-17rDcCaC8S8JAd1ck4rdhuPy_XoLZWrgL7-H8wF8NuWA9_hY28g3vhKTpnIKd7Y2jM1FBdplZnp4r0v9uojoCMIrJ1-8VH6c_7Va-8uWVNgTYwM1qW7t0Ke3ma?key=EXkTZUbQn2luVQaKRkVmI9s8)

- **Trigger:** `on: push`

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXe51o3Qp_JvNIj8Gt0ZASjwsr5fhHIdOnaeJeJ_VJqZiQ_jqAgrdnLe_Ufc1xZFo03Lj_m_v7LKI0IKc_08GCEOLtXOOIMyUydQsy3nITQMjmAxLCMz_JAwgDGxyWsHTVZtccT-gg?key=EXkTZUbQn2luVQaKRkVmI9s8)

The workflow runs when changes are pushed to the `update-figma-tokens` branch, but only if files in the `figma-tokens/input/**` folder are modified.

- **Workflow steps:**

1\. Transform Figma tokens

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXd90bjJYGmMHVqnyhMh2N3DbblxI3Z1lBbVL553mesGkGWLsid8-tb1pbOqKzAjmiWkIPt4Pxl1DmIDM3qAjan-dSLQK3pa988xob1-icxBnB_cTyD6H3873lO4Dh54HZRYUz4uAw?key=EXkTZUbQn2luVQaKRkVmI9s8)

**What it does:** Uses `token-transformer` [command](https://github.com/lukasoppermann/design-token-transformer) to process Figma tokens from the `figma-tokens/input/tokens.json` file.

**Result:** Generates transformed tokens in the `figma-tokens/transformed-tokens/tokens-transformed.json` ****file.

2\. Generate SCSS from tokens

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcN1lcRvmt1SKU7hbGldeKw_G-9QxswqBXE2U3ppVfJxIaLikuDfTn5zVd5HphoJqdYPCKBTZABEDifdKCJnyVdJvFNgwB8foorhQ2uz0h1yVWTq3P3Lzk_IENIZ--SYLpL-n0wNQ?key=EXkTZUbQn2luVQaKRkVmI9s8)

**What it does:** 

Executes the `build-tokens` script (figma-tokens/build-figma-tokens.mjs) to convert the JSON tokens into an SCSS file.

build-figma-tokens.mjs:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXe16fkfws69V3pvd_3eEf-xRtzRjoEEzpYXPjBxVHYSw_ks0vLhGfqnM-oJAzvLNR1M_IFLVy3_TnVDNnehpwq-ew3h45vKiw4fGQD-gnwXT4xALSp7qs9WKk3MwXu8IGFAUJRmAA?key=EXkTZUbQn2luVQaKRkVmI9s8)

config.json:

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdt4oIfOo6FEfxnTGFhdTDJyeUsA7aZihX_CnX5Oly96BA1hRXZ_t6CkUwi1KptOQs8J77ZjVdcPHrwVbIdUYTd_8nPjfOWz-sbyGJjBXu6hELjbp8L9Rnae8ZRze_majOIcRVI?key=EXkTZUbQn2luVQaKRkVmI9s8)

**Result:** SCSS variables are saved in the file `stories/assets/scss/figma-scss/_figma-variables.scss`.

3\. Create or update the branch

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXdBr5IZUp6Mn1YGBk3JmlXeBrhZaQ7iHkN9XmrTL_DDtd0GfmX3DlC01-nGgvR4pYjakPHXo3Hj1WhfYG1zB9tzwu2quJVX_xVC7yNGAzTVrr0qqoWce8icS3BgAgwMiTirv_Ufww?key=EXkTZUbQn2luVQaKRkVmI9s8)

**What it does:**

Configures Git to commit changes on behalf of the GitHub Actions bot.

Adds the updated `_figma-variables.scss` file.

Commits the changes if any.

**Result:** The `update-figma-tokens` branch is updated.

4\. Push changes

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXcbjz3xTLrFPvJmU-Qbk0f2614NQzx3dNJzYKYD7_OZm6YExnhx4H7QFcqSHcxwDIuwK78VSqNzJLOb8yKeKHk412yKlYi3H3RfMQOCRJbGcfML4tZak0l3Ei7kN5zPmR7FTgXcbg?key=EXkTZUbQn2luVQaKRkVmI9s8)

**What it does:** Pushes changes to the `update-figma-tokens` branch. If no changes exist, the command does nothing.

**Result:** Сhanges have pushed

5\. Automatic Pull Request

![](https://lh7-rt.googleusercontent.com/docsz/AD_4nXe3z5ZuYToW-OmvH4JHlbUaGwBTOfBcVxRw2MJ2u-9X33W4LhHMO28uA0SyUXFkvW6Md8LSdMIBtEE-v1MZB5D-AyNMpIV3sjcK2kHFkGCT3N2vIDT6iUKA_4vJChL5FyzcfL57mg?key=EXkTZUbQn2luVQaKRkVmI9s8)

**What it does:**

Creates a Pull Request (PR) with a title, description, base branch (`develop`), and target branch (`update-figma-tokens`).

Uses the GitHub API to create the PR.

**Result:** Automatically creates a PR with the updated SCSS variables.

