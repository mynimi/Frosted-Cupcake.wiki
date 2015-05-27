<a name="german"></a>[[English Version](#english)]
## Hintergrund Bild ändern

Das Hintergrund Bild zu ändern, ist ein einigen wenigen Schritten gemacht.

1. Lade dein Bild hoch und kopiere die URL
2. Öffne den Code des Templates (vom Dashboard auf den Blog und dann Vorlage)
3. Suche nach ` body{`
4. Vor der Änderung schaut das so aus:

    ```css
    body{
        background: fixed;
        background-color:#f2dad3;
        background-image: radial-gradient(#4d4954 15%, transparent 16%),
		radial-gradient(#6b94b8 /* ersetzt */ 15%, transparent 16%);
        background-size:20px 20px;
        background-position: 0 0, 50px 0px;
        font-family: Playfair Display, Lobster Two, Times New Roman, Serif;
        font-size: 16px;
        color: #4d4954;
    }
    ```

    Dann löschst du alles, was sich auf den Hintergrund bezieht, sodass folgendes Übrig bleibt:

    ```css
    body{
        font-family: Playfair Display, Lobster Two, Times New Roman, Serif;
        font-size: 16px;
        color: #4d4954;
    }
    ```
5. Oberhalb von `font-family` kannst du dann die neue Deklaration für den Hintergrund einfügen. Je nach dem was für ein Hintergrund du willst, gibt es verschiedene Optionen. Hier die geläufigsten:

    _gekachelt und fixiert - nutze dies für kleine Bilder, wie rahmenlose Patterns_
    
    ```css
    background: url(BILDLINK) repeat fixed;
    ```

    _gekachelt und nicht fixiert - nutze dies für kleine Bilder, wie rahmenlose Patterns_

    ```css
    background: url(BILDLINK) repeat;
    ```

    _den ganzen Hintergrund abdeckend und fixiert benutze hier grosse Bilder, die mindestens 1500px breit sind, sodass es nicht allzu verpixelt wird._

    ```css
    background: url(BILDLINK) fixed;
    background-size: cover;
    ```

    _den ganzen Hintergrund abdeckend und nicht fixiert benutze hier grosse Bilder, die mindestens 1500px breit sind, sodass es nicht allzu verpixelt wird._

    ```css
    background: url(BILDLINK);
    background-size: cover;
    ```

6. Speichern

---

<a name="english"></a>[[Deutsche Version](#german)]
## Change Background image

Changing the background image is super easy.

1. Upload your image and copy the URL
2. Open the Code of your Template. Dashboard, click on your blog and then on template
3. Search for ` body{`
4. Before changing anything the CSS looks like this:

    ```css
    body{
        background: fixed;
        background-color:#f2dad3;
        background-image: radial-gradient(#4d4954 15%, transparent 16%),
		radial-gradient(#6b94b8 /* ersetzt */ 15%, transparent 16%);
        background-size:20px 20px;
        background-position: 0 0, 50px 0px;
        font-family: Playfair Display, Lobster Two, Times New Roman, Serif;
        font-size: 16px;
        color: #4d4954;
    }
    ```

    Then you want to delete everything that comes from the Background until you are left with this:

    ```css
    body{
        font-family: Playfair Display, Lobster Two, Times New Roman, Serif;
        font-size: 16px;
        color: #4d4954;
    }
    ```
5. You then want to place your new declaration above `font-family`. Depending on what you want your background to look like, you need a few changes. Here a the ones I tend to use most.

    _repeating and fixed - use this for small image like seamless patterns_

    ```css
    background: url(BILDLINK) repeat fixed;
    ```

    _repeating and unfixed - use this for small image like seamless patterns_

    ```css
    background: url(BILDLINK) repeat;
    ```

    _covering the whole background and fixed. Use big images here with at least 1500px width, otherwise it may end up blurry_

    ```css
    background: url(BILDLINK) fixed;
    background-size: cover;
    ```

    _covering the whole background and unfixed. Use big images here with at least 1500px width, otherwise it may end up blurry_

    ```css
    background: url(BILDLINK);
    background-size: cover;
    ```

6. Save