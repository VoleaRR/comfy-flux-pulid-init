#!/usr/bin/env bash

# Остановка при ошибках (кроме тех, что в subshells), ошибка при отсутствии переменных
set -uo pipefail

# ====== ВАЖНЫЕ НАСТРОЙКИ ======
export GIT_TERMINAL_PROMPT=0

# Пути
BASE="/workspace/ComfyUI/models"
CUSTOM_NODES="/workspace/ComfyUI/custom_nodes"
LOG_DIR="/workspace/download_logs"

# Определение Python
if [ -f "/venv/main/bin/python" ]; then
    PYTHON="/venv/main/bin/python"
else
    PYTHON="python3"
fi

# Создаем папку логов
mkdir -p "$LOG_DIR"

# ====== ФУНКЦИЯ TG (Определяем первой, чтобы вызвать сразу) ======

send_telegram() {
    local message="$1"
    # Проверяем наличие токенов. :- означает "если пусто, то пусто"
    if [[ -n "${TG_BOT_TOKEN:-}" ]] && [[ -n "${TG_CHAT_ID:-}" ]]; then
        # Отправляем в фоне, чтобы не тормозить скрипт, но тут важно убедиться что curl есть
        curl -s -X POST "https://api.telegram.org/bot${TG_BOT_TOKEN}/sendMessage" \
            -d chat_id="${TG_CHAT_ID}" \
            -d text="${message}" \
            -d parse_mode="HTML" > /dev/null || true
    else
        echo "⚠️ Telegram credentials not found. Skipping notification."
    fi
}

# ====== ОТПРАВКА СТАРТОВОГО СООБЩЕНИЯ ======

echo "🚀 Starting async setup..."
START_MSG="<b>Vast.ai Instance Started!</b>%0A%0A🚀 Provisioning script initiated.%0A⏳ Installing nodes and downloading models..."
send_telegram "$START_MSG"

# ====== TIMER START ======
START_TIME=$(date +%s)

# ====== ФУНКЦИИ ЗАГРУЗКИ ======

download() {
  local dir="$1"
  local cmd="$2"
  local name="$3"

  mkdir -p "$dir"
  (
    cd "$dir"
    echo "⬇️  [$name] started"
    eval "$cmd"
    if [ $? -eq 0 ]; then
        echo "✅ [$name] finished"
    else
        echo "❌ [$name] failed"
    fi
  ) > "$LOG_DIR/$name.log" 2>&1 &
}

install_node() {
  local name="$1"
  local repo="$2"

  (
    echo "🧩 Installing custom node: $name"
    mkdir -p "$CUSTOM_NODES"
    cd "$CUSTOM_NODES"

    if [ ! -d "$name" ]; then
      git clone --depth 1 "$repo" "$name"
      echo "✅ $name cloned"
    else
      echo "ℹ️ $name already exists, skipping clone"
    fi

    if [ -f "$name/requirements.txt" ]; then
      echo "📦 Installing requirements for $name"
      "$PYTHON" -m pip install --no-cache-dir -r "$name/requirements.txt"
    fi

    echo "🎉 $name ready"
  ) > "$LOG_DIR/node_$name.log" 2>&1 &
}

# ====== BASE MODELS (FLUX) ======

# Формируем заголовок авторизации HF, если токен есть
HF_HEADER=""
if [[ -n "${HF_TOKEN:-}" ]]; then
    HF_HEADER="--header=\"Authorization: Bearer ${HF_TOKEN}\""
fi

download \
  "$BASE/unet" \
  "wget -c $HF_HEADER https://huggingface.co/Comfy-Org/flux1-dev/resolve/main/flux1-dev.safetensors" \
  "flux_unet"

download \
  "$BASE/vae" \
  "wget -c $HF_HEADER https://huggingface.co/black-forest-labs/FLUX.1-dev/resolve/main/ae.safetensors" \
  "flux_vae"

download \
  "$BASE/clip" \
  "wget -c https://huggingface.co/comfyanonymous/flux_text_encoders/resolve/main/clip_l.safetensors" \
  "clip_l"

download \
  "$BASE/clip" \
  "wget -c https://huggingface.co/comfyanonymous/flux_text_encoders/resolve/main/t5xxl_fp16.safetensors" \
  "t5xxl"

download \
  "$BASE/pulid" \
  "wget -c https://huggingface.co/guozinan/PuLID/resolve/main/pulid_flux_v0.9.1.safetensors" \
  "pulid"

# ====== LORAS (CivitAI) ======

LORA_DIR="$BASE/loras"
CIVITAI_AUTH=""

if [[ -n "${CIVITAI_API_KEY:-}" ]]; then
    CIVITAI_AUTH="-H \"Authorization: Bearer ${CIVITAI_API_KEY}\""
fi

dl_civit() {
    local filename="$1"
    local id="$2"
    local name="$3"
    local url="https://civitai.com/api/download/models/${id}"
    
    download "$LORA_DIR" \
      "curl -L -4 $CIVITAI_AUTH -o \"$filename\" \"$url\"" \
      "$name"
}

dl_civit "arcane_lora.safetensors" "947302" "arcane_lora"
dl_civit "sadamoto_yoshiyuki_style.safetensors" "792878" "sadamoto"
dl_civit "disney_mid_century.safetensors" "2265552" "disney_mid_century"
dl_civit "disney_start_plus_end.safetensors" "790552" "disney_start_plus_end"
dl_civit "konohavibe_style.safetensors" "1402111" "konohavibe"
dl_civit "on3pi3c3styl3.safetensors" "739481" "on3pi3c3"
dl_civit "onepiece_style.safetensors" "730567" "onepiece"
dl_civit "kimetsu_screencap_style.safetensors" "1883814" "kimetsu"
dl_civit "full_metal_alchemist.safetensors" "830774" "fullmetal"
dl_civit "road_to_el_dorado.safetensors" "1016758" "el_dorado"

# ====== CUSTOM NODES ======

install_node "comfyui-florence2"       "https://github.com/kijai/ComfyUI-Florence2.git"
install_node "comfyui_pulid_flux_ll"   "https://github.com/lldacing/ComfyUI_PuLID_Flux_ll.git"
install_node "comfyui-kjnodes"         "https://github.com/kijai/ComfyUI-KJNodes.git"

# ====== LLM (Florence-2) ======

(
  echo "🤖 Cloning Florence-2-base..."
  mkdir -p "$BASE/LLM"
  cd "$BASE/LLM"

  if [ ! -d "Florence-2-base" ]; then
    git clone --depth 1 https://huggingface.co/microsoft/Florence-2-base
    echo "✅ Florence-2-base cloned"
  else
    echo "ℹ️ Florence-2-base already exists"
  fi
) > "$LOG_DIR/florence2.log" 2>&1 &

# ====== PYTHON LIBS ======

(
  echo "📦 Installing insightface & facenet..."
  "$PYTHON" -m pip install --no-cache-dir onnxruntime-gpu
  "$PYTHON" -m pip install --no-cache-dir insightface
  "$PYTHON" -m pip install --no-cache-dir facenet-pytorch --no-deps
  echo "✅ Libraries installed"
) > "$LOG_DIR/libs_install.log" 2>&1 &

# ====== WAIT FOR PROCESSES ======

echo "⏳ Waiting for background tasks to finish..."
wait

# ====== FINALIZING ======

END_TIME=$(date +%s)
ELAPSED=$((END_TIME - START_TIME))

HOURS=$((ELAPSED / 3600))
MINUTES=$(((ELAPSED % 3600) / 60))
SECONDS=$((ELAPSED % 60))
TIME_STR=$(printf "%02d:%02d:%02d" "$HOURS" "$MINUTES" "$SECONDS")

echo "🎉 All tasks finished!"
echo "⏱️  Total time: $TIME_STR"
echo "📄 Logs are in: $LOG_DIR"

# ====== ОТПРАВКА ФИНАЛЬНОГО СООБЩЕНИЯ ======

END_MSG="<b>Vast.ai Instance Ready!</b>%0A%0A✅ Setup completed successfully.%0A⏱ Execution time: <code>${TIME_STR}</code>%0A🖥 Server is ready to use."
send_telegram "$END_MSG"
