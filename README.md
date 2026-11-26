# Ихфа — интерактивдуу тажвид презентациясы

React жана Vite менен түзүлгөн 14 слайддык интерактивдүү презентация.

## Локалдык колдонуу

### 1. Node.js орнотуу

Node.js 20 же жаңыраак версиясын [nodejs.org](https://nodejs.org/) сайтынын LTS версиясынан орнотуңуз.
Орнотуудан кийин терминалда текшериңиз:

```powershell
node --version
npm --version
```

### 2. Проектти VS Codeдо ачуу

Проект папкасын VS Code менен ачсаңыз же терминалдан ачсаңыз:

```powershell
code .
```

### 3. Көңүлгө алуу

Проект папкасында:

```powershell
npm install
npm run dev
```

Терминалда көрсөтүлгөн жергиликтүү даректи браузерде ачыңыз, адатта `http://localhost:5173`.

### Башка текшерүү командалары

```powershell
npm run build
npm run preview
```

## Навигация

- `→`: кийинки слайд
- `←`: мурунку слайд
- `F`: толук экран
- `Home`: биринчи слайд
- `End`: акыркы слайд
- Жепкек панелдеги тизме аркылуу каалаган слайдга өтүүгө болот.

Ачылган слайд браузердин LocalStorage'инде сакталат.

## GitHub

```powershell
git init
git add .
git commit -m "Create interactive Tajweed presentation"
git branch -M main
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```

## Vercel аркылуу публикация

1. [Vercel](https://vercel.com/) сайтында GitHub аккаунтуңуз менен кириңиз.
2. **Add New Project** басып, GitHubдагы репозиторийиңизди тандаңыз.
3. Framework Preview боюнча `Vite` автоматтык түрдө тандалышы керек.
4. Build Command: `npm run build`
5. Output Directory: `dist`
6. **Deploy** басып, публикацияны аяктаңыз.
