## ¿Como puedes adaptar la app a otras paginas?

Esta app esta hecha para funcionar 100% con [Animeflv](https://animeflv.net), sin embargo tiene arquitectura [MVVM-Live](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel) lo que significa que el modulo de datos y UI están separados lo que facilita un poco el proceso.

Para la extracción de datos uso la librería [Jspoon](https://github.com/DroidsOnRoids/jspoon) la cual combina la obtencion de datos con [Retrofit](http://square.github.io/retrofit/) con el parseo de HTML por CSS Selector de [Jsoup](https://jsoup.org/cookbook/extracting-data/selector-syntax), esto facilita las cosas ya que al obtener los datos nos devolverá la información en forma de objeto.

Estos objetos los hice compatibles con el framework de Google [Room](https://developer.android.com/training/data-storage/room/) el cual crea tablas en una base de datos con el esquema del objeto, nos deja obtener los datos en forma de objeto, y con el código auto generado nos ahorra tiempo.

Ya con todo el esquema explicado pasaremos a explicar el codigo:

* Todos los objetos compatibles con [Room](https://developer.android.com/training/data-storage/room/) estan contenidos en una sola [carpeta](https://github.com/jordyamc/UKIKU/tree/master/app/src/main/java/knf/kuma/pojos)
* Las funciones de datos (los que crean los objetos mediante [Retrofit](http://square.github.io/retrofit/) y guardan/obtienen los datos desde la base de datos) están dentro del [repositorio](https://github.com/jordyamc/UKIKU/blob/master/app/src/main/java/knf/kuma/retrofit/Repository.java)
* Las clases principales de datos tienen su propio ViewModel del cual se hace la llamada al [repositorio](https://github.com/jordyamc/UKIKU/blob/master/app/src/main/java/knf/kuma/retrofit/Repository.java)
  * Recientes: [RecentsViewModel](https://github.com/jordyamc/UKIKU/blob/master/app/src/main/java/knf/kuma/recents/RecentsViewModel.java)
  * Favoritos: [FavotiteViewModel](https://github.com/jordyamc/UKIKU/blob/master/app/src/main/java/knf/kuma/favorite/FavoriteViewModel.java)
  * Directorio: [DirectoryViewModel](https://github.com/jordyamc/UKIKU/blob/master/app/src/main/java/knf/kuma/directory/DirectoryViewModel.java)
  * Información de anime: [AnimeViewModel](https://github.com/jordyamc/UKIKU/blob/master/app/src/main/java/knf/kuma/animeinfo/AnimeViewModel.java)
  * Búsqueda: [SearchViewModel](https://github.com/jordyamc/UKIKU/blob/master/app/src/main/java/knf/kuma/search/SearchViewModel.java)

y con esto empezamos con la guía de como adaptar el código:

#### Paso 1: Adaptar el parser para otra pagina

Para este paso usaremos como ejemplo la información de anime: [AnimeObject](https://github.com/jordyamc/UKIKU/blob/master/app/src/main/java/knf/kuma/pojos/AnimeObject.java)

Dentro de este objeto esta separada la clase estática WebInfo la cual se usa con [CSS Selector](https://jsoup.org/cookbook/extracting-data/selector-syntax) para obtener los datos principales:

```java
public static class WebInfo {
        @Selector(value = "div.Image img[src]", attr = "src", format = "/(\\d+)[/.]")
        public String aid;
        @Selector(value = "meta[property='og:title']", attr = "content", format = "^ ?(.+ ?O?n?l?i?n?e?) Online", defValue = "Error")
        @ColumnInfo(name = "web_name")
        public String name;
        @Selector(value = "div.Image img[src]", attr = "src")
        public String img;
        @Selector(value = "div.Description p", defValue = "Sin descripcion")
        public String description;
        @Selector(value = "div.Ficha div.Container span", attr = "class")
        @ColumnInfo(name = "web_type")
        public String type;
        @Selector(value = "aside.SidebarA.BFixed p", attr = "class")
        @ColumnInfo(name = "web_state")
        public String state;
        @Selector(value = "meta[itemprop='ratingValue']", attr = "content")
        public String rate_stars;
        @Selector(value = "meta[itemprop='ratingCount']", attr = "content")
        public String rate_count;
        @Selector(value = "span.Date.fa-calendar", converter = DayConverter.class)
        public Day emisionDay;
        @Selector("nav.Nvgnrs a")
        public List<String> genres = new ArrayList<>();
        @Selector("ul.ListAnmRel li:has(a[href~=^\\/[a-z]+\\/\\d+\\/.+$])")
        public List<AnimeRelated> related = new ArrayList<>();
        @Ignore
        @Selector("script[type=text/javascript]:not([src])")
        public List<Element> scripts;
}
```

Como puedes ver cada variable tiene su propia anotación `@Selector()` cada uno corresponde a información dentro de la página como titulo, fecha de inicio, tipo, etc.

#### Paso 2: Adaptar las funciones del repositorio

El repositorio tiene 3 funciones:

* Crear los objetos de información
* Guardar los objetos en la base de datos para uso offline
* Cargar la información desde la base de datos en caso de estar offline

```java
public LiveData<AnimeObject> getAnime(Context context, final String link, final boolean persist) {
        final MutableLiveData<AnimeObject> data = new MutableLiveData<>();
        try {
            String base = link.substring(0, link.lastIndexOf("/") + 1);
            String rest = link.substring(link.lastIndexOf("/") + 1);
            final AnimeDAO dao = CacheDB.INSTANCE.animeDAO();
            //Usa la información guardada en la base de datos en caso de estar offline
            if (!Network.isConnected() && dao.existLink(link))
                return CacheDB.INSTANCE.animeDAO().getAnime(link); 
            getFactory(base).getAnime(BypassUtil.getStringCookie(context), BypassUtil.userAgent, rest).enqueue(new Callback<AnimeObject.WebInfo>() {
                @Override
                public void onResponse(@NonNull Call<AnimeObject.WebInfo> call, @NonNull Response<AnimeObject.WebInfo> response) {
                    try {
                        //Si existe algun error al conectar usa la información en la base de datos
                        if (response.body() == null || response.code() != 200) {
                            data.setValue(CacheDB.INSTANCE.animeDAO().getAnimeRaw(link));
                            return;
                        }
                        //Crear el objeto usando el WebInfo y guardar la nueva información en la base de datos
                        AnimeObject animeObject = new AnimeObject(link, response.body());
                        if (persist)
                            dao.insert(animeObject);
                        data.setValue(animeObject);
                    } catch (Exception e) {
                        data.setValue(null);
                    }
                }

                @Override
                public void onFailure(@NonNull Call<AnimeObject.WebInfo> call, @NonNull Throwable t) {
                    t.printStackTrace();
                    //Si existe algun error al conectar usa la información en la base de datos
                    data.setValue(CacheDB.INSTANCE.animeDAO().getAnimeRaw(link));
                }
            });
        } catch (Exception e) {
            e.printStackTrace();
            data.setValue(null);
        }
        return data;
}
```

Según la modificación que tengas que hacer en el paso uno puedes o no necesitar adaptar estas funciones.

## Paso 3: Modificar la UI para reflejar los cambios de datos

Cada pagina tiene su propia cantidad de datos, debes agregar o eliminar las partes que no estén en la nueva información.

![](https://github.com/jordyamc/UKIKU/blob/master/web/img/lay_ex_main.PNG) ![](https://github.com/jordyamc/UKIKU/blob/master/web/img/lay_ex_anime_info.PNG)

Tal vez esta sea la parte mas difícil, mas si apenas empiezas en este mundo de la programación, pero hey! no todo es fácil en esta vida.

Una vez modificada la UI tendrás que modificar parcialmente o si es demasiada modificación considera rehacer los ViewHolder, partes de la app donde se concentran todas las referencias e inicialización de las vistas, aquí es donde se configuran los valores iniciales, se establecen los OnClickListener, y después se llenan los campos usando la información del repositorio.

## Para finalizar

Se que modificar esta app no es fácil, no es que lo quisiera hacer así, si no que la hice lo mejor que pude, lo mejor optimizada y ligera posible, ahora, habiendo terminado de leer esta guía...

#### Diviértete modificandola! :D