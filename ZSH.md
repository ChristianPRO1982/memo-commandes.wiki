```
######
# PJ #
######

alias pja="cat ~/.zshrc | grep alias"

# CLEAN & APT UPDATE
alias pj_apt="clear && sudo apt autoremove --purge && sudo apt autoclean && sudo apt clean && sudo snap refresh && clear && sudo apt update -y && sudo apt full-upgrade -y && clear"
alias pj_apt_dont_clear="clear && sudo apt autoremove --purge && sudo apt autoclean && sudo snap refresh && sudo apt update && sudo apt upgrade"
alias pj_upd_dbeaver='sudo snap refresh dbeaver-ce --classic && dbeaver-ce --version'

# OLD
alias pj_venv="python3 -m venv venv && source venv/bin/activate && pip install --upgrade pip && pip install -r requirements.txt"

# UV
alias uvbm="uv version --bump major" # Create a major version, ex : 1.4.1 => 2.0.0
alias uvpc="clear && uv run pre-commit run --all-files" # Clear the terminal then run all pre-commit hooks on every file
alias uvdj="uv run python manage.py runserver" # Start the Django development server using uv environment
alias uvup="uv run pre-commit autoupdate && uv run pre-commit migrate-config" # Update pre-commit hooks to the latest versions and migrate config if needed
alias uvci="uv run ruff check . && uv run ruff format --check . && uv run pytest -q" # Full CI-like check: lint code, verify formatting, then run tests quietly
alias uvciqe="uv run ruff check . && uv run ruff format --check . && PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 uv run pytest -q" # Same CI check but disable pytest plugin autoload for faster and cleaner test runs
alias uvcir="uv run ruff check . && uv run ruff format --check ." # CI partial check: lint + formatting verification only (no tests)
alias uvcic="uv run coverage run -m pytest && uv run coverage report -m" # Run tests with coverage measurement and display missing lines in report
alias uvcip="uv run pytest" # Run pytest normally (no quiet mode)
alias uvrf="uv run ruff format ." # Automatically format the entire project using Ruff formatter

# DOCKER
alias dd="docker compose down"
alias ddu="docker compose down && docker compose up -d"
alias du="docker compose up -d"
alias ddub="docker compose down --remove-orphans --rmi local && docker compose up -d --build"
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dpsa='docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dcp='docker container prune -f'
alias pj_prune="docker volume prune -f && docker image prune -f && docker network prune -f && docker system prune -f && docker container prune -f"
alias pj_sql="/home/christianpro1982/sqldeveloper_rpm/opt/sqldeveloper/sqldeveloper.sh"

# cARThographie
alias ddupgc="cd /home/christianpro1982/Documents/cARThographie/cARThographie/opt/stacks/data/pg-carthographie && docker compose down && docker compose up -d"
alias ddublss="docker compose -f compose.yaml -f compose.dev.yaml up --build"
alias cdca="cd /home/christianpro1982/Documents/cARThographie"
alias cdls="cdca && cd lyrics-slide-show"
alias cdbd="cdca && cd BD-creator"
alias cdam="cdca && cd animation-messe"
alias cdqe="cdca && cd quiz-engine"
alias cdbu="cdca && cd blind-up"
alias cdas="cdca && cd audio-splitter"
alias cdcl="cdca && cd clavis"
alias cdma="cdca && cd Maestral"
alias cdcart="cdca && cd cARThographie"
alias djmsg='UV_CACHE_DIR=.uv-cache uv run python manage.py makemessages -l fr -l en && UV_CACHE_DIR=.uv-cache uv run python manage.py compilemessages'
alias djsetenvdev='set -a && source .env.dev.migrate && set +a'
alias djmakemigrations='uv run python manage.py makemigrations'
alias djmigrate='uv run python manage.py migrate'
alias djmig='djsetenvdev && djmakemigrations && djmigrate'

# YT/DLP
alias pj_yd_install="sudo snap install --edge yt-dlp"
alias pj_yd_update="sudo snap refresh --edge yt-dlp"
alias pj_yd=""

pj_yd_help() {
    cat <<'EOF'
yt-dlp — aide rapide PJ
=======================

Installation :
  pj_yd_install

Mise à jour :
  pj_yd_update

Télécharger une vidéo :
  yt-dlp "URL"

Télécharger la meilleure qualité :
  yt-dlp -f "bv*+ba/b" "URL"

Voir les formats disponibles :
  yt-dlp -F "URL"

Télécharger uniquement l'audio :
  yt-dlp -x "URL"

Télécharger le meilleur audio en MP3 :
  yt-dlp -f "ba" -x --audio-format mp3 "URL"

Télécharger une playlist :
  yt-dlp "URL_PLAYLIST"

Ignorer la playlist et prendre seulement la vidéo :
  yt-dlp --no-playlist "URL"

Choisir le dossier / nom :
  yt-dlp -o "$HOME/Vidéos/%(title)s.%(ext)s" "URL"

Aide complète :
  yt-dlp --help

Version :
  yt-dlp --version
EOF
}




if [ -f "$HOME/snap/code/214/.local/share/../bin/env" ]; then
    . "$HOME/snap/code/214/.local/share/../bin/env"
    export PATH="$HOME/snap/code/214/.local/bin:$PATH"
fi

if [ -f "$HOME/snap/code/217/.local/share/../bin/env" ]; then
    . "$HOME/snap/code/217/.local/share/../bin/env"
    export PATH="$HOME/snap/code/217/.local/bin:$PATH"
fi

export PATH="$HOME/.local/bin:$PATH"
```