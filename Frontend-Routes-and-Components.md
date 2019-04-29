# Frontend Routes and Components

#### `Root`
  * `App`
    * `NavBar`
    * (main app components)
    * `Footer`
---
#### Main App components (in title case)

#### `/` (user not signed in)
   * `Splash`

#### `/` (user signed in)

   * `FeaturedContentCarrousel`

   * `MovieIndex`
     * `MovieIndexItem`
        * `AddToList`

   * `SeriesIndex`
     * `SeriesIndexItem`
        * `AddToList`

   * `SearchForm`
     * `SearchFormItem`

#### `/login`
   * `SessionForm`

#### `/signup`
   * `SessionForm`

#### `/movies/:movieId`
   * `MovieShow`

#### `/series/:seriesId`
   * `SeriesShow`

#### `/series/:seriesId/:seasonId`
   * `EpisodeIndex`
      * `EpisodeIndexItem`
          * `AddToList`
   *  `SeasonShow`

#### `/list`
   * `ListIndex`
     * `ListIndexItem`
