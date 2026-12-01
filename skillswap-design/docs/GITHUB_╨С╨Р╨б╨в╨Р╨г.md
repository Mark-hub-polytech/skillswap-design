# GitHub: нөлден бастап

## 1. Бір реттік дайындық
1. github.com-да аккаунт аш (болса — өткізіп жібер).
2. Компьютерге git орнат: git-scm.com (Windows) немесе `brew install git` (Mac).
3. Тексер: терминалда `git --version`.
4. Өзіңді таныстыр (бір рет):

       git config --global user.name "Атың"
       git config --global user.email "почтаң@example.com"

## 2. Репозиторий жасау
1. github.com → жоғарғы оң жақ "+" → New repository.
2. Атауы: skillswap-design. Public таңда.
3. README, .gitignore, license қоспа (бұлар жергілікті бар).
4. Create repository.

## 3. Файлдарды жүктеу
Zip-ті аш, папкаға кір, терминал аш:

    cd skillswap-design
    git init
    git add .
    git commit -m "SkillSwap: бастапқы қаңқа"
    git branch -M main
    git remote add origin https://github.com/Mark-hub-polytech/skillswap-design.git
    git push -u origin main

Парольді сұраса: GitHub енді парольді қабылдамайды, браузер арқылы кіру терезесі шығады немесе `gh auth login` жаса.

## 4. Файлды ашу және өзгерту
- Сайтта: репозиторийге кіріп, файлды бас, қарындаш белгісі (Edit) → Commit changes.
- Компьютерде: файлды VS Code-та аш, өзгерт, содан:

      git add .
      git commit -m "не өзгерттің"
      git push

## 5. Тексеру
Репозиторий бетін жаңарт: файлдар көрінуі керек.

