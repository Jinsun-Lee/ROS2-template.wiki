# 0.1 Ubuntu 설치
목표: 노트북에 멀티부팅으로 Ubuntu 22.04 설치

<br>

## 0.1.1 Windows에서 설치 공간 확보
1. 윈도우 검색창에 `하드 디스크 파티션 만들기 및 포맷` 검색
2. 우분투를 설치할 드라이브를 선택하고 `볼륨 축소` 클릭   
3. 축소할 공간을 819,200 MiB (약 800GB)로 설정 후 축소 (`크기는 각자 조정`)

<img width="597" height="366" alt="image" src="https://github.com/user-attachments/assets/17a69b44-d4de-4744-aa83-d909ce521971" />    
<img width="597" height="386" alt="image" src="https://github.com/user-attachments/assets/6c7b7204-67cf-451e-ba6b-d0799515d661" />

<br><br>

## 0.1.2 부팅 USB로 Ubuntu 설치
1. 부팅 USB를 연결하고 PC 전원 종료
2. 전원을 켜고 계속 `F2(또는 DEL) 연타`하여 BIOS 진입
3. Boot Device Priority 설정에서 `UEFI: [USB 이름]`을 1순위로 변경 후 저장 및 종료
4. 부팅 메뉴에서 `Try or Install Ubuntu 선택` -> 오른쪽 Install Ubuntu 클릭
5. Continue 계속 클릭 -> Install Now -> 시간대 South Korea 설정 후 설치 진행
6. 설치 완료 후 Restart Now 클릭
7. 검은 화면에 `Please remove the installation medium...` 메시지가 뜨면 USB를 제거하고 Enter

<br><br>

# 0.2 Ubuntu 환경 설정
## 0.2.1 네트워크 연결
1. 우측 상단의 와이파이 아이콘 클릭
2. 연결할 와이파이 클릭
3. Address(IP), Netmask, Gateway, DNS 정보를 각각 입력 후 저장

<img width="597" height="309" alt="image" src="https://github.com/user-attachments/assets/aa4169f0-90ab-4059-ae84-59bf4fb8aa1e" />    
<img width="585" height="309" alt="image" src="https://github.com/user-attachments/assets/dbfd8fd5-dc4e-4e90-8c50-317afa3bf8db" />

<br><br>

## 0.2.2 한글 입력기 설치
```
sudo apt update
sudo apt install -y ibus-hangul
```

<br>

- **윈도우키 - Settings - Keyboard - Input Sources에서 Korean (Hangul) 추가**
- **그 외 언어 전부 삭제**
- **오른쪽 점 3개 - Preferences**

<img width="896" height="600" alt="image" src="https://github.com/user-attachments/assets/831f83b2-10a8-49f1-a3b1-288a8ed82518" />

- **Remove(R)로 모두 삭제**
- **Add(A) 누르고 한/영 키 누르기**
- **Apply(A) - OK(O)**

<img width="708" height="600" alt="image" src="https://github.com/user-attachments/assets/81757f77-cd79-4356-b4aa-4a1a0a4b2de4" />

<br><br>

## 0.2.3 GPU 설치
```
sudo apt update && sudo apt upgrade -y
ubuntu-drivers devices
```

출력 내용 중 recommended가 표시된 버전을 확인(예: 590-open)      
<img width="1540" height="1162" alt="image" src="https://github.com/user-attachments/assets/287a37f0-70f9-4938-846d-3a04202ddcae" />

```
sudo apt install nvidia-driver-590-open  # 본인의 추천 버전 숫자로 변경
sudo reboot
```

<br>

PyTorch 설치 (CUDA 12.8 대응)    
```
sudo apt install python3 python3-pip
pip3 install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu128
```

<br>

GPU 설치 확인    
터미널에 GPU_TEST를 입력했을 때 아래와 같이 출력되면 성공
```
python3 -c "import torch; print(f\"CUDA available: {torch.cuda.is_available()}\"); print(f\"GPU name: {torch.cuda.get_device_name(0) if torch.cuda.is_available() else None}\")"
```

<img width="800" height="406" alt="image" src="https://github.com/user-attachments/assets/4e9e81a4-7a75-4385-bc0d-c35acf9093b9" />

<br><br>

## 0.2.4 기타 설치 
**Chrome**
```
wget -q -O - https://dl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" | sudo tee /etc/apt/sources.list.d/google-chrome.list > /dev/null
sudo apt update && sudo apt install -y google-chrome-stable
```

<br>

**VS Code**
```
wget -O- https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor | sudo tee /usr/share/keyrings/vscode.gpg
echo deb [arch=amd64 signed-by=/usr/share/keyrings/vscode.gpg] https://packages.microsoft.com/repos/vscode stable main | sudo tee /etc/apt/sources.list.d/vscode.list
sudo apt update && sudo apt install code
```

<br>

**Discord**    
https://discord.com/download 에서 파일 다운로드
```
cd Downloads/
sudo dpkg -i discord-
```

<br>

**Github Desktop**
```
wget -O /tmp/github-desktop.deb https://github.com/shiftkey/desktop/releases/download/release-3.4.9-linux1/GitHubDesktop-linux-amd64-3.4.9-linux1.deb
sudo apt install -y /tmp/github-desktop.deb
```

<br>

**Gitlab 계정 저장**
```
git config --global credential.helper store
```
```
git config --global user.name "이름"
git config --global user.email "메일 
```

<br><br>

## 0.2.5 환경 설정 
**폴더 숨기기**
```
cat > ~/.hidden << 'EOF'
Downloads
Pictures
Templates
Documents
Music
Public
Videos
snap
Desktop
EOF
```

<br>

**기본 폴더 사이드바에서 숨기기**
```
sudo gedit ~/.config/user-dirs.dirs
```
```
XDG_TEMPLATES_DIR=""
XDG_PUBLICSHARE_DIR=""
XDG_DOCUMENTS_DIR=""
XDG_MUSIC_DIR=""
```
```
xdg-user-dirs-update
nautilus -q
```
로그아웃하고 다시 로그인

<br>

**우분투 터미널에서 모든 파일은 vscode로 열기**
```
echo 'export EDITOR="code -w"' >> ~/.bashrc
echo 'export VISUAL="code -w"' >> ~/.bashrc
source ~/.bashrc
```
```
xdg-mime default code.desktop text/plain
xdg-mime default code.desktop text/x-c++src
xdg-mime default code.desktop text/x-csrc
xdg-mime default code.desktop application/json
```

<br>

**듀얼 부팅 순서 설정 방법**      
GRUB_DEFAULT="Windows Boot Manager"로 바뀌었는지 확인하고 update할 것
````
sudo sed -i 's|^GRUB_DEFAULT=.*|GRUB_DEFAULT="'"$(grep "menuentry 'Windows" /boot/grub/grub.cfg | cut -d"'" -f2)"'"|' /etc/default/grub 
head -n 12 /etc/default/grub
````
````
sudo update-grub
````

<img width="1243" height="837" alt="image" src="https://github.com/user-attachments/assets/96da3196-833e-4e72-99c6-ad6e18953750" />

<br>


