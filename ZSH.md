```
######
# PJ #
######

alias pja="grep '^alias ' ~/.zshrc"

# CLEAN & APT UPDATE
alias pj_apt="sudo apt update && sudo apt full-upgrade -y && sudo apt autoremove --purge -y && sudo apt autoclean && sudo snap refresh"
alias pj_upd_dbeaver='sudo snap refresh dbeaver-ce --classic && dbeaver-ce --version'

# UV
uvr() {
  env -u VIRTUAL_ENV uv run "$@"
}
alias uvbm="uv version --bump major" # Create a major version, ex : 1.4.1 => 2.0.0
alias uvpc="clear && uvr run pre-commit run --all-files" # Clear the terminal then run all pre-commit hooks on every file
alias uvdj="uvr run python manage.py runserver" # Start the Django development server using uv environment
alias uvci="uvr run ruff check . && uv run ruff format --check . && uv run pytest -q" # Full CI-likecheck: lint code, verify formatting, then run tests quietly
alias uvciqe="uv run ruff check . && uv run ruff format --check . && PYTEST_DISABLE_PLUGIN_AUTOLOAD=1 uv run pytest -q" # Same CI check but disable pytest plugin autoload for faster and cleaner test runs
alias uvcir="uvr run ruff check . && uv run ruff format --check ." # CI partial check: lint + formatting verification only (no tests)
alias uvcic="uvr run coverage run -m pytest && uv run coverage report -m" # Run tests with coverage measurement and display missing lines in report
alias uvcip="uvr run pytest" # Run pytest normally (no quiet mode)
alias uvrf="uvr run ruff format ." # Automatically format the entire project using Ruff formatter

# DOCKER
alias dd="docker compose down"
alias ddu="docker compose down && docker compose up -d"
alias dup="docker compose up -d"
alias ddub="docker compose down --remove-orphans --rmi local && docker compose up -d --build"
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dpsa='docker ps -a --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dcp='docker container prune -f'
alias pj_prune="docker system prune -f"
alias pj_sql="/home/christianpro1982/sqldeveloper_rpm/opt/sqldeveloper/sqldeveloper.sh"

# cARThographie
export CARTHO_HOME="$HOME/Documents/projects/perso/cARThographie"
pyenvinfo() {
  printf "PWD=%s\n" "$PWD"
  printf "VIRTUAL_ENV=%s\n" "${VIRTUAL_ENV:-}"
  printf "SHELL_PYTHON=%s\n" "$(command -v python3)"
  printf "UV_PYTHON="
  env -u VIRTUAL_ENV uv run python -c 'import sys; print(sys.executable)'
}

amenv() {
  deactivate 2>/dev/null
  unset VIRTUAL_ENV
  cd "$CARTHO_HOME/animation-messe" || return
}

lssenv() {
  deactivate 2>/dev/null
  unset VIRTUAL_ENV
  cd "$CARTHO_HOME/lyrics-slide-show" || return
}
alias ddupgc='cd "$CARTHO_HOME/cARThographie/opt/stacks/data/pg-carthographie" && docker compose down && docker compose up -d'
alias ddublss="docker compose -f compose.yaml -f compose.dev.yaml up --build"
alias ddubam="docker compose --env-file .env.dev -f compose.yaml -f compose.dev.yaml -f compose.email.yaml up --build"
alias cdca='cd "$CARTHO_HOME"'
alias cdls='cd "$CARTHO_HOME/lyrics-slide-show"'
alias cdbd='cd "$CARTHO_HOME/BD-creator"'
alias cdam='cd "$CARTHO_HOME/animation-messe"'
alias cdqe='cd "$CARTHO_HOME/quiz-engine"'
alias cdbu='cd "$CARTHO_HOME/blind-up"'
alias cdas='cd "$CARTHO_HOME/audio-splitter"'
alias cdcl='cd "$CARTHO_HOME/clavis"'
alias cdma='cd "$CARTHO_HOME/Maestral"'
alias cdcart='cd "$CARTHO_HOME/cARThographie"'

# Django
djsetenvdev() {
  set -a
  if [ -f .env.dev ]; then
    source .env.dev
  else
    echo "Aucun fichier .env.dev dans $(pwd)" >&2
    set +a
    return 1
  fi
  DB_HOST=127.0.0.1
  DB_CONN_MAX_AGE=0
  set +a
}
alias djmsg='UV_CACHE_DIR=.uv-cache env -u VIRTUAL_ENV uv run python manage.py makemessages -l fr -len && UV_CACHE_DIR=.uv-cache env -u VIRTUAL_ENV uv run python manage.py compilemessages'
alias djmakemigrations='uvr python manage.py makemigrations'
alias djmigrate='uvr python manage.py migrate'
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