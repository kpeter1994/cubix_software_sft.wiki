# Frontend

## Bevezetés

A projekt célja egy portfóliókezelő webalkalmazás fejlesztése, amely lehetővé teszi a felhasználók számára, hogy regisztráció után portfóliókat hozzanak létre, és ezekhez részvénycsomagokat adjanak hozzá. Az alkalmazás célja, hogy egyszerű és hatékony módon támogassa a felhasználókat portfólióik teljesítményének nyomon követésében.

Emellett a projekt hangsúlyt fektet a szoftverfejlesztési eszközök és módszerek alkalmazásának és bemutatásának teljes folyamatára, a kezdeti tervezéstől egészen a végső kiadásig. Fontos cél továbbá az esetleges hibák azonosítása, elemzése és dokumentálása, hogy ezekből tanulva javíthatók legyenek a jövőbeli fejlesztési folyamatok.

## Telepítés

### Követelmények
- Node.js verzió: (pl. 18.x vagy 20.x) vagy Docker Desktop

### Függőségek telepítése

`npm insatall`

### Környezetváltozók konfigurálása
.env fájl bemutatása

`BACKEND_URL=http://localhost:5000`

### Fejlesztői környezet indítása

`npm run dev`

### Projekt buildlése

`npm run build`

### Projekt product indítása
`node .output/server/index.mjs`

# Dokumentáció a használt könyvtárakról

Ez a dokumentáció részletezi a **Nuxt alkalmazás** által használt könyvtárakat, azok szerepét, és hogyan lehet őket hatékonyan használni.

---

## Dependencies (Függőségek)

### Általános Könyvtárak
- **`nuxt`**: A Nuxt 3 keretrendszer az alkalmazás alapja. Lehetővé teszi az univerzális alkalmazásfejlesztést statikusan generált és SSR támogatással.
- **`vue`**: A Vue.js a frontend-keretrendszer, amely a Nuxt alapját képezi.
- **`vue-router`**: Útvonalkezelés Vue.js alapú alkalmazásokhoz.

### UI és Animáció
- **`@nuxt/icon`**: Könnyű ikonkezelés Nuxt alkalmazásokban.
- **`@nuxt/fonts`**: Egyedi fontok egyszerű integrálása Nuxt projekteknél.
- **`@nuxtjs/color-mode`**: Sötét/világos mód támogatása a felhasználói felületen.
- **`@morev/vue-transitions`**: Kész animációs tranzíciók Vue projektekhez.
- **`tailwind-variants`**: Variánsok létrehozása Tailwind CSS-ben.
- **`tailwindcss-animate`**: Animációk Tailwind CSS segítségével.

### Tailwind CSS
- **`@nuxtjs/tailwindcss`**: Tailwind CSS integráció Nuxt projektekhez.
- **`@tailwindcss/forms`**: Formázott űrlapok Tailwind CSS-ben.

### Állapotkezelés
- **`pinia`**: Modern állapotkezelő rendszer Vue alkalmazásokhoz.
- **`@pinia/nuxt`**: Pinia integráció Nuxt-hoz.

### Űrlapkezelés és Érvényesítés
- **`@vee-validate/nuxt`**: Űrlapérvényesítés Nuxt projektekben.
- **`@vee-validate/yup`**: Yup validátorok használata Vee-Validate-hez.
- **`yup`**: Adatsémák validálása.

### Nemzetköziesítés
- **`@internationalized/date`** és **`@internationalized/number`**: Nemzetközi dátum- és számformátumok kezelése.

### Diagramok és Táblázatok
- **`apexcharts`**: Interaktív diagramok készítése.
- **`vue3-apexcharts`**: ApexCharts Vue 3 támogatással.
- **`@tanstack/vue-table`**: Teljesen testreszabható táblázatok Vue-hoz.
- **`datatables.net-*`**: Adattáblák interaktív funkciókkal (pl. keresés, export).

### Adatgenerálás és Adatkezelés
- **`@faker-js/faker`**: Dummy adatok generálása fejlesztési vagy tesztelési célokra.
- **`dayjs`**: Könnyű dátumkezelés.
- **`jszip`**: ZIP fájlok kezelése.

### Komponensek és Widgetek
- **`@vueform/multiselect`**: Többválasztós legördülő lista.
- **`@vueform/slider`**: Csúszkás értékválasztó.
- **`embla-carousel`** és **`embla-carousel-vue`**: Interaktív képcsúszkák.
- **`radix-vue`**: Fejlett UI komponensek Radix alapokon.
- **`vue-currency-input`**: Pénznemek kezelésére alkalmas input mező.

### Vizualizáció
- **`@unovis/ts`** és **`@unovis/vue`**: Vizualizációs könyvtárak Vue támogatással.

### Egyéb
- **`vue-sonner`**: Értesítések Vue-ban.
- **`vaul-vue`**: Fejlett komponensek használata (pl. drag and drop).

---

## DevDependencies (Fejlesztői függőségek)

### Kódminőség és Stílus
- **`prettier`**: Kódfomázás.
- **`@ianvs/prettier-plugin-sort-imports`**: Importok automatikus rendezése Prettier-ben.
- **`prettier-plugin-tailwindcss`**: Tailwind CSS-hez optimalizált kódformázás.

### Típusellenőrzés
- **`typescript`**: Típusbiztos fejlesztés JavaScript-ben.

### Naptár és Időkezelés
- **`@samk-dev/nuxt-vcalendar`**: Naptárak és dátumkezelés Nuxt projektekben.
- **`@vueuse/core`** és **`@vueuse/nuxt`**: Hasznos eszközök és hookok Vue/Nuxt alkalmazásokhoz.

---

## A projekt szerkezete

- **`frontend/`**: Az alkalmazás fő mappája.
  - **`components/`**: Újrafelhasználható komponensek.
  - **`composable/`**: Újrafelhasználható logikai funkciók és Vue composable-ek, mint például API hívások vagy állapotkezelés.
  - **`pages/`**: Oldalszintű fájlok. Minden fájl egy-egy útvonalat reprezentál az alkalmazásban.
  - **`layouts/`**: Globális elrendezési sablonok, például alapértelmezett vagy adminisztrációs elrendezések.
  - **`store/`**: Állapotkezelő Pinia modulok, amelyek a globális állapotot kezelik.
  - **`middleware/`**: Útvonalvédelmi logikák. Ezek a fájlok például ellenőrzik, hogy a felhasználó be van-e jelentkezve az adott oldal elérése előtt.
  - **`plugins/`**: Külső könyvtárak vagy bővítmények regisztrálása.
  - **`utils/`**: Kisebb segédfunkciók és segédprogramok.

## Kapcsolódás az API-hoz

Az API kapcsolatot a Nuxt alapértelmezett `$fetch` metódusa biztosítja.

Az autentikációval ellátott API kapcsolatot a `composables/useApiFetch.ts` fájl tartalmazza, amely kiterjeszti a `$fetch` funkcionalitását, és kezeli az olyan kiegészítő elemeket, mint az autentikációs tokenek vagy az alapértelmezett fejlécbeállítások.

```javascript
export const useApiFetch = async (path: string, options: any = {}) => {

  const token = localStorage.getItem('authToken');

  const defaultHeaders = {
    baseURL: useRuntimeConfig().public.backendUrl,
    headers: {
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
    },
    ...options,
  };

  return $fetch(path, defaultHeaders);

}