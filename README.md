[01;34m/home/ubuntu/ai-manga-reader[0m
├── [00mREADME.md[0m
├── [01;34mapp[0m
│   ├── [00mbuild.gradle.kts[0m
│   ├── [00mproguard-rules.pro[0m
│   └── [01;34msrc[0m
│       └── [01;34mmain[0m
│           ├── [00mAndroidManifest.xml[0m
│           ├── [01;34mjava[0m
│           │   └── [01;34mcom[0m
│           │       └── [01;34maimanga[0m
│           │           └── [01;34mreader[0m
│           │               ├── [00mAiMangaReaderApp.kt[0m
│           │               ├── [01;34mdata[0m
│           │               │   ├── [01;34mlocal[0m
│           │               │   │   ├── [00mMangaDatabase.kt[0m
│           │               │   │   ├── [01;34mdao[0m
│           │               │   │   │   ├── [00mChapterDao.kt[0m
│           │               │   │   │   ├── [00mMangaDao.kt[0m
│           │               │   │   │   ├── [00mReadingProgressDao.kt[0m
│           │               │   │   │   └── [00mTranslatedTextDao.kt[0m
│           │               │   │   └── [01;34mentity[0m
│           │               │   │       ├── [00mChapterEntity.kt[0m
│           │               │   │       ├── [00mMangaEntity.kt[0m
│           │               │   │       ├── [00mReadingProgressEntity.kt[0m
│           │               │   │       └── [00mTranslatedTextEntity.kt[0m
│           │               │   ├── [01;34mmodel[0m
│           │               │   │   └── [01;34mdto[0m
│           │               │   │       ├── [00mMangaDexResponses.kt[0m
│           │               │   │       └── [00mTranslationDtos.kt[0m
│           │               │   ├── [01;34mremote[0m
│           │               │   │   └── [01;34mapi[0m
│           │               │   │       ├── [00mMangaDexApi.kt[0m
│           │               │   │       └── [00mTranslationApi.kt[0m
│           │               │   └── [01;34mrepository[0m
│           │               │       ├── [00mChapterRepositoryImpl.kt[0m
│           │               │       ├── [00mMangaRepositoryImpl.kt[0m
│           │               │       ├── [00mReadingProgressRepositoryImpl.kt[0m
│           │               │       └── [00mTranslationRepositoryImpl.kt[0m
│           │               ├── [01;34mdi[0m
│           │               │   └── [00mAppModule.kt[0m
│           │               ├── [01;34mdomain[0m
│           │               │   ├── [01;34mmodel[0m
│           │               │   │   ├── [00mChapter.kt[0m
│           │               │   │   ├── [00mChapterPage.kt[0m
│           │               │   │   ├── [00mManga.kt[0m
│           │               │   │   ├── [00mOCRResult.kt[0m
│           │               │   │   ├── [00mReadingProgress.kt[0m
│           │               │   │   └── [00mTranslatedText.kt[0m
│           │               │   └── [01;34mrepository[0m
│           │               │       ├── [00mChapterRepository.kt[0m
│           │               │       ├── [00mMangaRepository.kt[0m
│           │               │       ├── [00mReadingProgressRepository.kt[0m
│           │               │       └── [00mTranslationRepository.kt[0m
│           │               ├── [01;34mnetwork[0m
│           │               │   ├── [00mResult.kt[0m
│           │               │   └── [00mRetryInterceptor.kt[0m
│           │               ├── [01;34mpresentation[0m
│           │               │   ├── [00mMainActivity.kt[0m
│           │               │   ├── [01;34mcomponents[0m
│           │               │   │   └── [00mMangaCoverImage.kt[0m
│           │               │   ├── [01;34mnavigation[0m
│           │               │   │   ├── [00mAppNavigation.kt[0m
│           │               │   │   ├── [00mBottomNavItem.kt[0m
│           │               │   │   ├── [00mBottomNavigationBar.kt[0m
│           │               │   │   └── [00mScreen.kt[0m
│           │               │   ├── [01;34mscreens[0m
│           │               │   │   ├── [01;34mbrowse[0m
│           │               │   │   │   └── [00mBrowseScreen.kt[0m
│           │               │   │   ├── [01;34mchapter_list[0m
│           │               │   │   │   └── [00mChapterListScreen.kt[0m
│           │               │   │   ├── [01;34mhistory[0m
│           │               │   │   │   └── [00mHistoryScreen.kt[0m
│           │               │   │   ├── [01;34mlibrary[0m
│           │               │   │   │   └── [00mLibraryScreen.kt[0m
│           │               │   │   ├── [01;34mmanga_detail[0m
│           │               │   │   │   └── [00mMangaDetailScreen.kt[0m
│           │               │   │   ├── [01;34mreader[0m
│           │               │   │   │   ├── [00mReaderScreen.kt[0m
│           │               │   │   │   ├── [00mTranslationOverlay.kt[0m
│           │               │   │   │   └── [00mZoomableImage.kt[0m
│           │               │   │   └── [01;34msettings[0m
│           │               │   │       └── [00mSettingsScreen.kt[0m
│           │               │   ├── [01;34mtheme[0m
│           │               │   │   ├── [00mColor.kt[0m
│           │               │   │   ├── [00mTheme.kt[0m
│           │               │   │   └── [00mType.kt[0m
│           │               │   └── [01;34mviewmodel[0m
│           │               │       ├── [00mChapterListViewModel.kt[0m
│           │               │       ├── [00mHistoryViewModel.kt[0m
│           │               │       ├── [00mLibraryViewModel.kt[0m
│           │               │       ├── [00mMangaDetailViewModel.kt[0m
│           │               │       ├── [00mReaderViewModel.kt[0m
│           │               │       ├── [00mSearchViewModel.kt[0m
│           │               │       └── [00mSettingsViewModel.kt[0m
│           │               ├── [01;34mservice[0m
│           │               │   ├── [01;34mocr[0m
│           │               │   │   └── [00mOCRCoordinator.kt[0m
│           │               │   ├── [01;34mtranslation[0m
│           │               │   │   └── [00mTranslationService.kt[0m
│           │               │   └── [01;34mtts[0m
│           │               │       └── [00mTTSService.kt[0m
│           │               └── [01;34mutils[0m
│           │                   └── [00mConstants.kt[0m
│           └── [01;34mres[0m
│               ├── [01;34mdrawable[0m
│               │   ├── [00mic_launcher_background.xml[0m
│               │   └── [00mic_launcher_foreground.xml[0m
│               ├── [01;34mmipmap-anydpi-v26[0m
│               │   ├── [00mic_launcher.xml[0m
│               │   └── [00mic_launcher_round.xml[0m
│               ├── [01;34mvalues[0m
│               │   ├── [00mcolors.xml[0m
│               │   ├── [00mstrings.xml[0m
│               │   └── [00mthemes.xml[0m
│               └── [01;34mxml[0m
│                   ├── [00mbackup_rules.xml[0m
│                   ├── [00mdata_extraction_rules.xml[0m
│                   └── [00mfile_paths.xml[0m
├── [00mbuild.gradle.kts[0m
├── [01;34mgradle[0m
│   └── [01;34mwrapper[0m
│       └── [00mgradle-wrapper.properties[0m
├── [00mgradle.properties[0m
├── [00msettings.gradle.kts[0m
└── [01;34m{app[0m
    └── [01;34msrc[0m
        └── [01;34mmain[0m
            └── [01;34mjava[0m
                └── [01;34mcom[0m
                    └── [01;34maimanga[0m
                        └── [01;34mreader[0m
                            └── [01;34m{data[0m
                                └── [01;34m{local[0m
                                    └── [01;34m{dao,entity},remote[0m
                                        └── [01;34mapi,repository,model[0m
                                            └── [01;34m{dto,mapper},di,network,utils},domain[0m
                                                └── [01;34m{model,repository,usecase},presentation[0m
                                                    └── [01;34m{screens[0m
                                                        └── [01;34m{library,manga_detail,chapter_list,reader,components},viewmodel,navigation,theme,components},service[0m
                                                            └── [01;34m{ocr,translation,tts}},app[0m
                                                                └── [01;34msrc[0m
                                                                    └── [01;34mmain[0m
                                                                        └── [01;34mres[0m
                                                                            └── [01;34m{values,drawable,mipmap-hdpi,mipmap-mdpi,mipmap-xhdpi,mipmap-xxhdpi,mipmap-xxxhdpi},app[0m
                                                                                └── [01;34msrc[0m
                                                                                    └── [01;34mmain[0m
                                                                                        └── [01;34mres[0m
                                                                                            └── [01;34mxml,gradle[0m
                                                                                                └── [01;34mwrapper,buildSrc[0m
                                                                                                    └── [01;34msrc[0m
                                                                                                        └── [01;34mmain[0m
                                                                                                            └── [01;34mkotlin}[0m

75 directories, 78 files
