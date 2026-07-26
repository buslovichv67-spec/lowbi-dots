#!/bin/bash

# Auto-fix permissions if needed
if [ ! -x "$0" ]; then
    echo "Lowbi Dots: fixing execution permissions..."
    sudo chmod +x "$0"
    echo "Done! Please run the script again."
    exit 0
fi

CYAN='\033[0;36m'
NC='\033[0m'

# Greeting messages (with memes)
messages=(
    "Computa, make this terminal look cool."
    "The Spurs know how to TAKE the lead, they just don't know how to HOLD the lead."
    "i use arch btw"
)

rand=$((RANDOM % ${#messages[@]}))
welcome="${messages[$rand]}"

clear

# ASCII art
cat << "EOF"
   ██╗      ██████╗ ██╗    ██╗██████╗ ██╗
   ██║     ██╔═══██╗██║    ██║██╔══██╗██║
   ██║     ██║   ██║██║ █╗ ██║██████╔╝██║
   ██║     ██║   ██║██║███╗██║██╔══██╗██║
   ███████╗╚██████╔╝╚███╔███╔╝██████╔╝██║
   ╚══════╝ ╚═════╝  ╚══╝╚══╝ ╚═════╝ ╚═╝
   ██████╗  ██████╗ ████████╗███████╗
   ██╔══██╗██╔═══██╗╚══██╔══╝██╔════╝
   ██║  ██║██║   ██║   ██║   ███████╗
   ██║  ██║██║   ██║   ██║   ╚════██║
   ██████╔╝╚██████╔╝   ██║   ███████║
   ╚═════╝  ╚═════╝    ╚═╝   ╚══════╝
EOF

echo -e "${CYAN}Lowbi Dots v1.0${NC}"
echo -e "${CYAN}${welcome}${NC}"
echo ""

# Menu options
options=(
    "Caelestia"
    "Ilyamiro"
    "ML4W"
    "HyDE"
    "JaKooLit"
    "HyprDriftDE"
    "end-4"
    "Exit"
)
selected=0

# Command mapping
get_command() {
    case $1 in
        0) echo "git clone https://github.com/caelestia-dots/caelestia.git ~/caelestia && cd ~/caelestia && ./install.sh" ;;
        1) echo "git clone https://github.com/ilyamiro/imperative-dots.git ~/ilyamiro && cd ~/ilyamiro && ./install.sh" ;;
        2) echo "git clone https://github.com/mylinuxforwork/dotfiles.git ~/ml4w && cd ~/ml4w && ./install.sh" ;;
        3) echo "git clone https://github.com/prasanthrangan/hyprdots.git ~/hyde && cd ~/hyde && ./install.sh" ;;
        4) echo "git clone https://github.com/JaKooLit/Hyprland-Dots.git ~/jakoolit && cd ~/jakoolit && ./install.sh" ;;
        5) echo "git clone https://github.com/HyprDrifter/HyprDriftDE.git ~/drift && cd ~/drift && ./install.sh" ;;
        6) echo "git clone https://github.com/end-4/dots-hyprland.git ~/end4 && cd ~/end4 && ./install.sh" ;;
    esac
}

# Main loop
while true; do
    echo "Select a dotfiles setup:"
    for i in "${!options[@]}"; do
        # Добавляем пустую строку перед Exit
        if [ $i -eq $((${#options[@]}-1)) ]; then
            echo ""  # отступ перед Exit
        fi
        if [ $i -eq $selected ]; then
            echo -e "${CYAN}→ ${options[$i]}${NC}"
        else
            echo "  ${options[$i]}"
        fi
    done
    echo -e "\n[↑/↓] — navigate, [Enter] — select"

    read -rsn1 key
    case "$key" in
        $'\x1b')
            read -rsn2 key
            case "$key" in
                '[A') ((selected--)); [ $selected -lt 0 ] && selected=$((${#options[@]}-1)) ;;
                '[B') ((selected++)); [ $selected -ge ${#options[@]} ] && selected=0 ;;
            esac
            ;;
        '')
            if [ $selected -eq $((${#options[@]}-1)) ]; then
                echo -e "${CYAN}Shut the f*ck up.${NC}"
                exit 0
            fi
            clear
            echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
            echo -e "${CYAN}Command for ${options[$selected]}:${NC}"
            echo ""
            get_command $selected
            echo ""
            echo "[Enter] — copy to clipboard"
            echo "[Esc] — back to menu"
            echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
            while true; do
                read -rsn1 key2
                case "$key2" in
                    '')
                        get_command $selected | xclip -selection clipboard
                        echo -e "\n✅ Copied to clipboard!"
                        echo "Press any key to continue..."
                        read -rsn1
                        break
                        ;;
                    $'\x1b')
                        clear
                        cat << "EOF"
   ██╗      ██████╗ ██╗    ██╗██████╗ ██╗
   ██║     ██╔═══██╗██║    ██║██╔══██╗██║
   ██║     ██║   ██║██║ █╗ ██║██████╔╝██║
   ██║     ██║   ██║██║███╗██║██╔══██╗██║
   ███████╗╚██████╔╝╚███╔███╔╝██████╔╝██║
   ╚══════╝ ╚═════╝  ╚══╝╚══╝ ╚═════╝ ╚═╝
   ██████╗  ██████╗ ████████╗███████╗
   ██╔══██╗██╔═══██╗╚══██╔══╝██╔════╝
   ██║  ██║██║   ██║   ██║   ███████╗
   ██║  ██║██║   ██║   ██║   ╚════██║
   ██████╔╝╚██████╔╝   ██║   ███████║
   ╚═════╝  ╚═════╝    ╚═╝   ╚══════╝
EOF
                        echo -e "${CYAN}${welcome}${NC}"
                        break
                        ;;
                esac
            done
            ;;
    esac
    clear
    cat << "EOF"
   ██╗      ██████╗ ██╗    ██╗██████╗ ██╗
   ██║     ██╔═══██╗██║    ██║██╔══██╗██║
   ██║     ██║   ██║██║ █╗ ██║██████╔╝██║
   ██║     ██║   ██║██║███╗██║██╔══██╗██║
   ███████╗╚██████╔╝╚███╔███╔╝██████╔╝██║
   ╚══════╝ ╚═════╝  ╚══╝╚══╝ ╚═════╝ ╚═╝
   ██████╗  ██████╗ ████████╗███████╗
   ██╔══██╗██╔═══██╗╚══██╔══╝██╔════╝
   ██║  ██║██║   ██║   ██║   ███████╗
   ██║  ██║██║   ██║   ██║   ╚════██║
   ██████╔╝╚██████╔╝   ██║   ███████║
   ╚═════╝  ╚═════╝    ╚═╝   ╚══════╝
EOF
    echo -e "${CYAN}${welcome}${NC}"
done 










yea 
