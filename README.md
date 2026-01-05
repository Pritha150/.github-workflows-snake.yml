name: Generate Contribution Snake

on:
  schedule:
    - cron: "0 0 * * *"   
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Generate Snake
        uses: Platane/snk@v3
        with:
          github_user_name: Pritha150
          outputs: |
            dist/github-contribution-grid-snake.svg

      - name: Push Snake to Repo
        uses: crazy-max/ghaction-github-pages@v3
        with:
          target_branch: main
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
