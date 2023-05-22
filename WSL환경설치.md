- WSL (Windows Subsystem for Linux) 환경에 PDF변환기 설치 방법입니다.
- 예시의 WSL 배포판은 Ubuntu 입니다.
- LibreOffice와 폰트를 설치합니다.
  ```
  $ sudo apt install -y fonts-nanum* 
  $ sudo apt install -y libreoffice-core libreoffice-writer libreoffice-calc libreoffice-impress libreoffice-math libreoffice-java-common --no-install-recommends
  $ sudo apt install ttf-mscorefonts-installer
  ```
- (옵션) H2O restart extension을 설치합니다.
  ```
  $ sudo unopkg add --shared H2Orestart.oxt
  ```
- LibreOfficePdfConverter를 빌드합니다.
  ```
  $ git clone https://github.com/ebandal/LibreOfficePdfConverter.git
  $ cd LibreOfficePdfConverter/
  $ sudo apt install -y maven (maven이 설치되지 않았으면 설치합니다.)  
  $ mvn clean package
  ```
- Windows 탐색기를 열고 로컬디스크 C 에 아래의 폴더를 생성합니다.
  - C:\PDFCONV\disk\input
  - C:\PDFCONV\disk\output


