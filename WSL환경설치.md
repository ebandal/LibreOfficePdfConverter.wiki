- WSL (Windows Subsystem for Linux) 환경에 PDF변환기 설치 방법입니다.
- Windows 탐색기를 열고 로컬디스크 C 에 아래의 폴더를 생성합니다.
  - C:\PDFCONV\disk\input
  - C:\PDFCONV\disk\output
- 명령어창에서 wsl를 실행합니다. 예시의 WSL 배포판은 Ubuntu 입니다.
  ```
  C:\Users\ebandal>wsl
  /mnt/c/Users/ebandal$ cd
  $
  ```
- wsl환경에서 LibreOffice와 폰트를 설치합니다.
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
  $ cp target/LibreOfficePdfConverter-0.0.1-SNAPSHOT.jar /mnt/c/PDFCONV/
  ```
- 명령어창을 열고 LibreOfficePdfConverter를 실행합니다.
  ```
  C:\Users\ebandal> cd C:\PDFCONV
  C:\PDFCONV>java -Dfile.encoding=UTF-8 -jar LibreOfficePdfConverter-0.0.1-SNAPSHOT.jar
  ```
- 브라우저를 실행하고 아래의 페이지를 엽니다.
  - http://localhost:8080/
  - ![image](https://github.com/ebandal/LibreOfficePdfConverter/assets/114871013/73d99005-e648-431c-8896-7b6f87b7e14e)
- 변환할 파일을 드래그드롭 합니다.
- 변환이 완료되면 "PDF보기"를 선택합니다.


