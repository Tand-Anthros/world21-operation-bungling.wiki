[< назад к вики](../wiki)

нам нужен nvm для нашей системы. для windows можно скачать приложение nvm или ubuntu wsl очень советую установить, так как вся разработка ведется на линукс
- [приложение nvm для windows](https://github.com/coreybutler/nvm-windows/releases)
- или ubuntu wsl можно установить в microsoft store

и если у вас linux (или wsl на windows) он ставится командами
- `wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash`
- `source ~/.bashrc`
- `cd /mnt/c` для тех кто использует wsl то перейти в корень жесткого диска можно этой командой

если вы скопировали (или склонировали) этот репозиторий. то последующие шаги не потребуются
- просто сделайте `npm ci` а далее `npm run dev` что начать работу

разработка будет на данный момент исключительно с использование nodejs + chakra-ui. что бы установить node используйте nvm:
- `nvm install 18` (для установки последней 18 вресии nvm)
- `nvm ls` (для просмотра текущих установленных версий)
- `nvm alias default 18` (для установки версии как стандартной)
- `nvm use 18` (для использования версии в текущем проекте)
- `npm --version` и `node --version` (для просмотра текущих версий npm и node)

после нам требуется инициализировать проект (следуйте инструкции в консоли), а так же параллельно установим зависимости:
- `cd "папка_с_проектами"` (папка где будет распологатся директория вашего проекта)
- `npx create-next-app@latest` (создание нового приложения Next.js с использованием последней версии)
- `cd "имя_проекта_из_npx"`
- `npm init`
- `npm install @chakra-ui/react @emotion/react @emotion/styled framer-motion` (установка Chakra UI для стилизации и Framer Motion для анимации)
- 'npm ci' (если запускаете скачанный репозиторий впервые)

теперь последний шаг, запустите ваше приложение!
- `npm run dev`
- посмотрите консоль там будет ссылка на которой вы можете открыть свое приложение

теперь можно перейти в src/pages/index.js и изменить код по вашему желанию, поздравляю вы только что установили nodejs, советую использовать chakra-ui так как у неё очень удобные и красивые компоненты

так же я люблю использовать typescript. если вы тоже его любите но конкретно типизацию переменных указывать вам не хочется, но дополните tsconfig вот этими параметрами:
```json
"compilerOptions": {
  "strict": false,
  "noImplicitAny": false,
}
```

помимо этого нам нужно где то хостить и смотреть на то как работает игра. для этого tandy разработал систему с github pages. это конечно несколько медленее чем работать с установленным репозиторием но не требует не каких знаний языков программирования для внесенения изменений
... (опишу нюансы позже)

дополнительные полезные ссылки:
- [chakra-themes](https://v2.chakra-ui.com/docs/styled-system/theme)
- [color-picker](https://www.w3schools.com/colors/colors_picker.asp)
- [deploy-gh-pages](https://www.freecodecamp.org/news/how-to-deploy-next-js-app-to-github-pages/)
- [material-disign](https://m3.material.io/styles/color/system/overview)
- [site-host-with-db](https://vercel.com/)
- [конструктор chakra](https://openchakra.app/)