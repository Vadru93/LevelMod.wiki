# Functions
| Name | Params | Returns | Example | Description |
| :- | :- | :- | :- | :- |
| Wait | **int** / **float** followed by units: **seconds / second / Frames / frame / gameframes / gameframe / movie** | **true** | `Wait 5 Seconds` | Waits to continue executing the script until a given time is passed. Actually for gameframe it assumes 60 fps, so maybe we should change it to actual gameframe value? |
| PrintStruct | ? | **true** | ? | Prints script information, striped out of the exe |
| Printf | **string** | **true** | `printf "Hello World!"` | Prints a string to console, the output will start with **"Script -"** followed by the **string**. Only works in debug mode |
| SetHackFlag | ? | ? | ? | ? |
| HackFlagIsSet | ? | ? | ? | ? |
| SetCurrentSkaterProfile | ? | ? | ? | ? |
| CurrentSkaterProfileIs | ? | ? | ? | ? |
| AddSkaterProfile | ? | ? | ? | ? |
| SyncPlayer2Profile | ? | ? | ? | ? |
| EnableSkaterRotation | ? | ? | ? | ? |
| DisableSkaterRotation | ? | ? | ? | ? |
| ResetSkaterRotation | ? | ? | ? | ? |
| SetSkaterRotationPad | ? | ? | ? | ? |
| LoadLevelGeometry | ? | ? | ? | ? |
| LoadNodeArray | ? | ? | ? | ? |
| ReLoadNodeArray | ? | ? | ? | ? |
| ParseNodeArray | ? | ? | ? | ? |
| SetRenderModeCPU | ? | ? | ? | ? |
| SetRenderModeVU | ? | ? | ? | ? |
| SetBackgroundColor | ? | ? | ? | ? |
| SetBSPAmbientColor | ? | ? | ? | ? |
| SetDFFAmbientColor | ? | ? | ? | ? |
| SetDFFDirectColor | ? | ? | ? | ? |
| SetDFFDirectRotation | ? | ? | ? | ? |
| SetDFFDirectActive | ? | ? | ? | ? |
| SetDynamicLightModulationFactor | ? | ? | ? | ? |
| SetClippingDistances | ? | ? | ? | ? |
| SetTrivialFarZClip | ? | ? | ? | ? |
| SetWorldSize | ? | ? | ? | ? |
| SetMovementVelocity | ? | ? | ? | ? |
| SetRotateVelocity | ? | ? | ? | ? |
| SkaterLastScoreLandedGreaterThan | ? | ? | ? | ? |
| SkaterLastScoreLandedLessThan | ? | ? | ? | ? |
| SkaterTotalScoreGreaterThan | ? | ? | ? | ? |
| SkaterTotalScoreLessThan | ? | ? | ? | ? |
| SkaterCurrentScorePotGreaterThan | ? | ? | ? | ? |
| SkaterCurrentScorePotLessThan | ? | ? | ? | ? |
| SkaterSpeedGreaterThan | ? | ? | ? | ? |
| SkaterSpeedLessThan | ? | ? | ? | ? |
| ToggleAlwaysSpecial | ? | ? | ? | ? |
| OnReload | - | - | - | dummy func |
| ResetEngine | ? | ? | ? | ? |
| ResetSkaters | ? | ? | ? | ? |
| SetVideoMode | ? | ? | ? | ? |
| ToggleMetrics | ? | ? | ? | ? |
| ToggleVRAMViewer | ? | ? | ? | ? |
| ToggleLightViewer | ? | ? | ? | ? |
| DumpVRAMUsage | ? | ? | ? | ? |
| SetVRAMPackContext | ? | ? | ? | ? |
| ToggleImageViewer | ? | ? | ? | ? |
| ToggleSkater | ? | ? | ? | ? |
| ReloadCurrentSkater | ? | ? | ? | ? |
| ViewSkaterModel | ? | ? | ? | ? |
| RemoveAllSkaters | ? | ? | ? | ? |
| Cleanup | ? | ? | ? | ? |
| debugrendermode | ? | ? | ? | ? |
| debugtoggletextureupload | ? | ? | ? | ? |
| debugtoggletexturedraw | ? | ? | ? | ? |
| debugtogglepointdraw | ? | ? | ? | ? |
| debugrendertest1 | ? | ? | ? | ? |
| debugrendertest2 | ? | ? | ? | ? |
| IsZero | ? | ? | ? | ? |
| IntegerEquals | ? | ? | ? | ? |
| ChecksumEquals | ? | ? | ? | ? |
| StringEquals | ? | ? | ? | ? |
| ArrayContains | ? | ? | ? | ? |
| KenTest1 | ? | ? | ? | ? |
| KenTest2 | ? | ? | ? | ? |
| CustomSkaterFilenameDefined | ? | ? | ? | ? |
| GetCustomSkaterFilename | ? | ? | ? | ? |
| CurrentSkaterIsPro | ? | ? | ? | ? |
| EnableEvent | ? | ? | ? | ? |
| DisableEvent | ? | ? | ? | ? |
| EditingPark | ? | ? | ? | ? |
| GetParkName | ? | ? | ? | ? |
| ParkEditorThemeWasSwitched | ? | ? | ? | ? |
| GetGoalsCompleted | ? | ? | ? | ? |
| GetNextLevelRequirements | ? | ? | ? | ? |
| MenuIsShown | ? | ? | ? | ? |
| MenuIsSelected | ? | ? | ? | ? |
| DecksAreSpinning | ? | ? | ? | ? |
| InitializeMemCardFilesMenu | ? | ? | ? | ? |
| SetUpFilesMenu | ? | ? | ? | ? |
| NoFiles | ? | ? | ? | ? |
| FilesMenuIsSave | ? | ? | ? | ? |
| EnoughRoomOnCard | ? | ? | ? | ? |
| MemCardFileExists | ? | ? | ? | ? |
| DeleteMemCardFile | ? | ? | ? | ? |
| FormatCard | ? | ? | ? | ? |
| CardIsInSlot | ? | ? | ? | ? |
| CardIsFormatted | ? | ? | ? | ? |
| SaveFailedDueToInsufficientSpace | ? | ? | ? | ? |
| CreateDialogBox | ? | ? | ? | ? |
| SaveToMemoryCard | ? | ? | ? | ? |
| LoadFromMemoryCard | ? | ? | ? | ? |
| ForEachIn | array, do = function, params = struct | ? | `ForEachIn master_sfx_list do = LoadSfx params = { <...> }` | A foreach loop implementation. It loops through all items in the given array and executes do param function passing the given params. |
| UpdateWheelColor | ? | ? | ? | ? |
| ApplyChangeGamma | ? | ? | ? | ? |
| MoveMenu | ? | ? | ? | ? |
| AttemptMenuSelect | ? | ? | ? | ? |
| MakeMenuZoomOn | ? | ? | ? | ? |
| MakeMenuPopOffScreen | ? | ? | ? | ? |
| DisplayCorrectDeckSet | ? | ? | ? | ? |
| UpdateCareerInfoMenu | ? | ? | ? | ? |
| UpdateSliderInfoMenu | ? | ? | ? | ? |
| GotParam | param name as symbol | **true/false** | `IF GotParam special` | Checks if current function was passed a certain param. |
| LaunchCommand | ? | ? | ? | ? |
| JumpToScript | ? | ? | ? | ? |
| GotoPreserveParams | ? | ? | ? | ? |
| GotoRandomScript | array of scripts | ? | `GotoRandomScript [ StandIdle OtherIdle BoardIdle ]` | Jumps to random script from the given array of scripts. |
| PreloadModel | ? | ? | ? | ? |
| LaunchPanelMessage | ? | ? | ? | ? |
| LaunchLocalPanelMessage | ? | ? | ? | ? |
| KillMessages | ? | ? | ? | ? |
| ChangeLocalMessage | ? | ? | ? | ? |
| LaunchConsoleMessage | ? | ? | ? | ? |
| FireMenuEvent | ? | ? | ? | ? |
| ToggleViewMode | ? | ? | ? | ? |
| ToggleRenderMode | ? | ? | ? | ? |
| ScreenShot | ? | ? | ? | ? |
| SetStat | ? | ? | ? | ? |
| LoadFont | ? | ? | ? | ? |
| UnloadFont | ? | ? | ? | ? |
| LoadSprite | ? | ? | ? | ? |
| UnloadSprite | ? | ? | ? | ? |
| ToggleStats | ? | ? | ? | ? |
| ToggleMetricItem | ? | ? | ? | ? |
| ToggleMemMetrics | ? | ? | ? | ? |
| ReplayInit | ? | ? | ? | ? |
| SetReplayMode | ? | ? | ? | ? |
| ReplayModeEquals | ? | ? | ? | ? |
| LoadCorrectSkaterForReplay | ? | ? | ? | ? |
| LoadSound | ? | ? | ? | ? |
| PlaySound | sound name as symbol, [vol = int], [pitch = int] | ? | `PlaySound TimeoutA Vol = 75 pitch = 110` | Plays sound. |
| SetSfxReverb | ? | ? | ? | ? |
| SetSfxVolume | ? | ? | ? | ? |
| SetSfxDropoff | ? | ? | ? | ? |
| SetTerrainSfxProperties | ? | ? | ? | ? |
| SetTerrainParticleProperties | ? | ? | ? | ? |
| SetMusicVolume | ? | ? | ? | ? |
| PlayTrack | ? | ? | ? | ? |
| SkipMusicTrack | ? | ? | ? | ? |
| PauseMusic | ? | ? | ? | ? |
| StopMusic | ? | ? | ? | ? |
| SetMusicMode | ? | ? | ? | ? |
| SetRandomMode | ? | ? | ? | ? |
| LoadMusicHeader | ? | ? | ? | ? |
| LoadStreamHeader | ? | ? | ? | ? |
| StreamIsAvailable | ? | ? | ? | ? |
| AddMusicTrack | **string** | ? | `AddMusicTrack "ambiance\ware"` | Adds MP3 file to playlist, limited by 25 entries. |
| ClearMusicTrackList | ? | ? | ? | ? |
| LoadStream | ? | ? | ? | ? |
| PlayStream | ? | ? | ? | ? |
| StopStream | ? | ? | ? | ? |
| PauseStream | ? | ? | ? | ? |
| PlayMovie | ? | ? | ? | ? |
| ReadNewExceptions | ? | ? | ? | ? |
| SetGameType | ? | ? | ? | ? |
| TestGameType | ? | ? | ? | ? |
| TestRequestedGameType | ? | ? | ? | ? |
| ChangeLevel | ? | ? | ? | ? |
| LaunchLevel | ? | ? | ? | ? |
| RequestLevel | ? | ? | ? | ? |
| SetGameState | ? | ? | ? | ? |
| Retry | ? | ? | ? | ? |
| ResetLevel | ? | ? | ? | ? |
| Create | ? | ? | ? | ? |
| Kill | ? | ? | ? | ? |
| Visible | ? | ? | ? | ? |
| Invisible | ? | ? | ? | ? |
| Shatter | ? | ? | ? | ? |
| ToggleSkaterCamMode | ? | ? | ? | ? |
| PlaySkaterCamAnim | ? | ? | ? | ? |
| SetSkaterCamAnimSkippable | ? | ? | ? | ? |
| SkaterCamAnimFinished | ? | ? | ? | ? |
| SkaterCamAnimHeld | ? | ? | ? | ? |
| SetSkaterCamLerpReductionTimer | ? | ? | ? | ? |
| SkaterDebugOn | ? | ? | ? | ? |
| SkaterDebugOff | ? | ? | ? | ? |
| IfDebugOn | ? | ? | ? | ? |
| IfDebugOff | ? | ? | ? | ? |
| CD | ? | ? | ? | ? |
| NotCD | ? | ? | ? | ? |
| CasArtist | ? | ? | ? | ? |
| NotCasArtist | ? | ? | ? | ? |
| SendFlag | ? | ? | ? | ? |
| ClearFlag | ? | ? | ? | ? |
| QueryFlag | ? | ? | ? | ? |
| SendException | ? | ? | ? | ? |
| IsAlive | ? | ? | ? | ? |
| MakeSkaterGoto | ? | ? | ? | ? |
| MakeSkaterGosub | ? | ? | ? | ? |
| MenuOnScreen | ? | ? | ? | ? |
| LaunchMenuScreen | ? | ? | ? | ? |
| SetFrontEndPad | ? | ? | ? | ? |
| UseBothPadsInFrontEnd | ? | ? | ? | ? |
| UseOnePadInFrontEnd | ? | ? | ? | ? |
| ControllerPressed | ? | ? | ? | ? |
| ControllerDebounce | ? | ? | ? | ? |
| FrontEndSetActive | ? | ? | ? | ? |
| FrontEndSetInactive | ? | ? | ? | ? |
| SetScreenMode | ? | ? | ? | ? |
| SetScreenModeFromGameMode | ? | ? | ? | ? |
| SpawnScript | ? | ? | ? | ? |
| SpawnSkaterScript | ? | ? | ? | ? |
| KillSpawnedScript | ? | ? | ? | ? |
| PauseSkaters | ? | ? | ? | ? |
| UnPauseSkaters | ? | ? | ? | ? |
| PauseSkater | ? | ? | ? | ? |
| UnPauseSkater | ? | ? | ? | ? |
| PauseGame | ? | ? | ? | ? |
| UnPauseGame | ? | ? | ? | ? |
| PauseClock | ? | ? | ? | ? |
| UnPauseClock | ? | ? | ? | ? |
| ShowClock | ? | ? | ? | ? |
| HideClock | ? | ? | ? | ? |
| ResetClock | ? | ? | ? | ? |
| DoFlash | ? | ? | ? | ? |
| SetCASViewer | ? | ? | ? | ? |
| InPreFile | ? | ? | ? | ? |
| LoadPreFile | ? | ? | ? | ? |
| UnloadPreFile | ? | ? | ? | ? |
| StartServer | ? | ? | ? | ? |
| SpawnCrown | ? | ? | ? | ? |
| SpawnCTF | ? | ? | ? | ? |
| SpawnBeachball | ? | ? | ? | ? |
| SpawnZones | ? | ? | ? | ? |
| SpawnCompass | ? | ? | ? | ? |
| FindServers | ? | ? | ? | ? |
| JoinServer | ? | ? | ? | ? |
| LeaveServer | ? | ? | ? | ? |
| SetNetworkMode | ? | ? | ? | ? |
| SetServerMode | ? | ? | ? | ? |
| StartNetworkGame | ? | ? | ? | ? |
| OverrideGameModeOptions | ? | ? | ? | ? |
| ResetCamera | ? | ? | ? | ? |
| InitializeTrickMenus | ? | ? | ? | ? |
| UninitializeTrickMenus | ? | ? | ? | ? |
| PopulateTrickMenus | ? | ? | ? | ? |
| InitializeSFXMenus | ? | ? | ? | ? |
| GetValueFromVolume | ? | ? | ? | ? |
| SetSliderValue | ? | ? | ? | ? |
| SetVolumeFromValue | ? | ? | ? | ? |
| InitializeCASMenus | ? | ? | ? | ? |
| AttachNewCASEventHandler | ? | ? | ? | ? |
| UpdateStatsElements | ? | ? | ? | ? |
| DisableAllCasMenusExcept | ? | ? | ? | ? |
| UpdateStatsUI | ? | ? | ? | ? |
| ResetSkaterProfile | ? | ? | ? | ? |
| ResetDefaultAppearance | ? | ? | ? | ? |
| ResetDefaultTricks | ? | ? | ? | ? |
| ResetDefaultStats | ? | ? | ? | ? |
| RandomizeAppearance | ? | ? | ? | ? |
| PrintCurrentAppearance | ? | ? | ? | ? |
| SetNeversoftSkater | ? | ? | ? | ? |
| CurrentProfileIsLocked | ? | ? | ? | ? |
| SetIconTexture | ? | ? | ? | ? |
| MemViewToggle | ? | ? | ? | ? |
| EnableFog | ? | ? | ? | ? |
| DisableFog | ? | ? | ? | ? |
| SetFogDistance | ? | ? | ? | ? |
| SetFogColor | ? | ? | ? | ? |
| Change | ? | ? | ? | ? |
| PreferenceEquals | ? | ? | ? | ? |
| SetUIFromPreferences | ? | ? | ? | ? |
| SetUIFromSkaterProfile | ? | ? | ? | ? |
| SetPreference | ? | ? | ? | ? |
| SetPreferencesFromUI | ? | ? | ? | ? |
| MemPushContext | ? | ? | ? | ? |
| MemPopContext | ? | ? | ? | ? |
| LoadAndSetTexDict | ? | ? | ? | ? |
| LoadTexDictModel | ? | ? | ? | ? |
| SaveTexDict | ? | ? | ? | ? |
| ProfileTasks | ? | ? | ? | ? |
| ToggleConsole | ? | ? | ? | ? |
| UseNetworkPreferences | ? | ? | ? | ? |
| StopAllScripts | ? | ? | ? | ? |
| SetMenuElementText | ? | ? | ? | ? |
| MakeTextMenuElementStatic | ? | ? | ? | ? |
| FirstTimeThisIsCalled | ? | ? | ? | ? |
| VibrationIsOn | ? | ? | ? | ? |
| VibrationOff | ? | ? | ? | ? |
| VibrationOn | ? | ? | ? | ? |
| EnableActuators | ? | ? | ? | ? |
| AutoKickIsOn | ? | ? | ? | ? |
| AutoKickOn | ? | ? | ? | ? |
| AutoKickOff | ? | ? | ? | ? |
| SpinTapsAreOn | ? | ? | ? | ? |
| SpinTapsOn | ? | ? | ? | ? |
| SpinTapsOff | ? | ? | ? | ? |
| ConnectToInternet | ? | ? | ? | ? |
| DisconnectFromInternet | ? | ? | ? | ? |
| InNetGame | ? | ? | ? | ? |
| DumpScripts | ? | ? | ? | ? |
| SetSlomo | ? | ? | ? | ? |
| SetArenaSize | ? | ? | ? | ? |
| ToggleNetMetrics | ? | ? | ? | ? |
| LoadNextUnlockedPro | ? | ? | ? | ? |
| GetCurrentProDisplayInfo | ? | ? | ? | ? |
| SetPlayerAppearance | ? | ? | ? | ? |
| SetParticleSysVisibility | ? | ? | ? | ? |
| TogglePlayerNames | ? | ? | ? | ? |
| SetCurrentGameType | ? | ? | ? | ? |
| DumpNetMessageStats | ? | ? | ? | ? |
| NotifyBailDone | ? | ? | ? | ? |
| DisplayLoadingScreen | ? | ? | ? | ? |
| HideLoadingScreen | ? | ? | ? | ? |
| ParkEditorCommand | ? | ? | ? | ? |
| ParkEditorGetGapName | ? | ? | ? | ? |
| ParkEditorSetGapName | ? | ? | ? | ? |
| IsCustomPark | ? | ? | ? | ? |
| IsUnsavedPark | ? | ? | ? | ? |
| ObserveNextSkater | ? | ? | ? | ? |
| PrintMemInfo | ? | ? | ? | ? |
| AnalyzeHeap | ? | ? | ? | ? |
| CareerStartLevel | ? | ? | ? | ? |
| CareerLevelIs | ? | ? | ? | ? |
| CareerReset | ? | ? | ? | ? |
| SetGoal | ? | ? | ? | ? |
| UnSetGoal | ? | ? | ? | ? |
| GetGoal | ? | ? | ? | ? |
| JustGotGoal | ? | ? | ? | ? |
| SetFlag | ? | ? | ? | ? |
| UnSetFlag | ? | ? | ? | ? |
| GetFlag | ? | ? | ? | ? |
| UnlockNextSecret | ? | ? | ? | ? |
| JustGotFlag | ? | ? | ? | ? |
| SetScoreGoal | ? | ? | ? | ? |
| ClearScoreGoals | ? | ? | ? | ? |
| SetGlobalFlag | ? | ? | ? | ? |
| UnSetGlobalFlag | ? | ? | ? | ? |
| GetGlobalFlag | ? | ? | ? | ? |
| ProfileEquals | ? | ? | ? | ? |
| IsCareerMode | ? | ? | ? | ? |
| IsCompetition | ? | ? | ? | ? |
| EndRun | ? | ? | ? | ? |
| AllowPause | ? | ? | ? | ? |
| EnterObserverMode | ? | ? | ? | ? |
| RefreshServerList | ? | ? | ? | ? |
| SetJoinMode | ? | ? | ? | ? |
| LaunchEvent | ? | ? | ? | ? |
| SwitchToMenu | ? | ? | ? | ? |
| PauseGameFlow | ? | ? | ? | ? |
| UnpauseGameFlow | ? | ? | ? | ? |
| InFrontEnd | ? | ? | ? | ? |
| InSplitScreenGame | ? | ? | ? | ? |
| GameModeEquals | ? | ? | ? | ? |
| OnServer | ? | ? | ? | ? |
| ShouldEndRun | ? | ? | ? | ? |
| LoadRequestedLevel | ? | ? | ? | ? |
| TogglePanel | ? | ? | ? | ? |
| InitializeSkaters | ? | ? | ? | ? |
| SkatersAreReady | ? | ? | ? | ? |
| RestartLevel | ? | ? | ? | ? |
| EndRunSelected | ? | ? | ? | ? |
| AllSkatersAreIdle | ? | ? | ? | ? |
| FirstTrickStarted | ? | ? | ? | ? |
| FirstTrickCompleted | ? | ? | ? | ? |
| SpawnLevelScript | ? | ? | ? | ? |
| CalculateFinalScores | ? | ? | ? | ? |
| ReinsertSkaters | ? | ? | ? | ? |
| UnhookSkaters | ? | ? | ? | ? |
| HookUpSkaters | ? | ? | ? | ? |
| ShouldRunIntroScript | ? | ? | ? | ? |
| IntroScriptFinished | ? | ? | ? | ? |
| LoadSkaters | ? | ? | ? | ? |
| ToggleScores | ? | ? | ? | ? |
| ApplySplitScreenOptions | ? | ? | ? | ? |
| ApplyToSkaterProfile | ? | ? | ? | ? |
| ApplyColorToSkaterProfile | ? | ? | ? | ? |
| RefreshSkaterColors | ? | ? | ? | ? |
| IsTrue | ? | ? | ? | ? |
| GetCurrentLevel | ? | ? | ? | ? |
| StartCompetition | ? | ? | ? | ? |
| EndCompetition | ? | ? | ? | ? |
| CompetitionEnded | ? | ? | ? | ? |
| StartCompetitionRun | ? | ? | ? | ? |
| EndCompetitionRun | ? | ? | ? | ? |
| StartHorse | ? | ? | ? | ? |
| EndHorse | ? | ? | ? | ? |
| HorseEnded | ? | ? | ? | ? |
| HorseStatusEquals | ? | ? | ? | ? |
| StartHorseRun | ? | ? | ? | ? |
| EndHorseRun | ? | ? | ? | ? |
| SwitchHorsePlayers | ? | ? | ? | ? |
| UpdateHorseDisplay | ? | ? | ? | ? |
| ApplyToHorsePanelString | ? | ? | ? | ? |
| IsCurrentHorseSkater | ? | ? | ? | ? |
| PanelMessagesOnscreen | ? | ? | ? | ? |
| XTriggered | ? | ? | ? | ? |
| UsePad | ? | ? | ? | ? |
| ReplayTest | ? | ? | ? | ? |
| CreatePanels | ? | ? | ? | ? |
| DeletePanel | ? | ? | ? | ? |
| InMultiplayerGame | ? | ? | ? | ? |
| ToggleShadowType | ? | ? | ? | ? |
| IsTopJudge | ? | ? | ? | ? |
| PlaceIs | ? | ? | ? | ? |
| RoundIs | ? | ? | ? | ? |
| CreateMenu | ? | ? | ? | ? |
| AttachChild | ? | ? | ? | ? |
| CreateAndAttachMenu | ? | ? | ? | ? |
| AttachEventHandler | ? | ? | ? | ? |
| AttachScript | ? | ? | ? | ? |
| SetProperty | ? | ? | ? | ? |
| SetDefaultProperty | ? | ? | ? | ? |
| DestroyElement | ? | ? | ? | ? |
| DepopulateMenu | ? | ? | ? | ? |
| GameFlow | ? | ? | ? | ? |
| SetCompetition | ? | ? | ? | ? |
| AwardStatPoint | ? | ? | ? | ? |
| ApplyStatChange | ? | ? | ? | ? |
| AwardSpecialTrickSlot | ? | ? | ? | ? |
| UpdateSkaterStats | ? | ? | ? | ? |
| GoalsGreaterThan | ? | ? | ? | ? |
| GoalsEqualTo | ? | ? | ? | ? |
| MedalsGreaterThan | ? | ? | ? | ? |
| MedalsEqualTo | ? | ? | ? | ? |
| StartServerList | ? | ? | ? | ? |
| JoinWithPassword | ? | ? | ? | ? |
| TestNetworkSetup | ? | ? | ? | ? |
| GetRecordText | ? | ? | ? | ? |
| UpdateRecords | ? | ? | ? | ? |
| SendChatMessage | ? | ? | ? | ? |
| InSlapGame | ? | ? | ? | ? |
| LoadPendingPlayers | ? | ? | ? | ? |
| StopServerList | ? | ? | ? | ? |
| FreeServerList | ? | ? | ? | ? |
| LaunchQueuedScripts | ? | ? | ? | ? |
| IsObserving | ? | ? | ? | ? |
| HideMenu | ? | ? | ? | ? |
| GetInitialsString | ? | ? | ? | ? |
| SetInitialsString | ? | ? | ? | ? |
| UpdateInitials | ? | ? | ? | ? |
| NewRecord | ? | ? | ? | ? |
| DumpMenuTree | ? | ? | ? | ? |
| AttachToSkater | ? | ? | ? | ? |
| TryCheatString | ? | ? | ? | ? |
| LevelIs | ? | ? | ? | ? |
| StartNetworkLobby | ? | ? | ? | ? |
| ObserversAllowed | ? | ? | ? | ? |
| NumPlayersAllowed | ? | ? | ? | ? |
| AutoDNS | ? | ? | ? | ? |
| UsingDefaultMasterServers | ? | ? | ? | ? |
| UsingDHCP | ? | ? | ? | ? |
| InInternetMode | ? | ? | ? | ? |
| LoadExecPS2 | ? | ? | ? | ? |
| GameIsOver | ? | ? | ? | ? |
| EnteringNetGame | ? | ? | ? | ? |
| DeviceChosen | ? | ? | ? | ? |
| TrickOffAllObjects | ? | ? | ? | ? |
| DumpHeaps | ? | ? | ? | ? |
| ResetPS2 | ? | ? | ? | ? |
| ResetHD | ? | ? | ? | ? |
| PAL | ? | ? | ? | ? |
| English | ? | ? | ? | ? |
| QuitGame | ? | ? | ? | ? |
| SetPrimaryControllerName | ? | ? | ? | ? |
| InitializeControllerMenu | ? | ? | ? | ? |
| GameModeChecksumEquals | ? | ? | ? | ? |
| SetTeamMode | ? | ? | ? | ? |
| InTeamGame | ? | ? | ? | ? |
| ChooseTeam | ? | ? | ? | ? |
| InvokeScreen | ? | ? | ? | ? |
| CloseScreen | ? | ? | ? | ? |
| RestripWorld | ? | ? | ? | ? |
| MouseShowCursor | ? | ? | ? | ? |
| ClipPlaneEnabled | ? | ? | ? | ? |
| DoDeferredStart | ? | ? | ? | ? |
| DoDeferredInternetConnect | ? | ? | ? | ? |
| DeferredLaunchServer | ? | ? | ? | ? |
| GameTypePrefEquals | ? | ? | ? | ? |
| GetVersionNumber | ? | ? | ? | ? |
# Member Functions
| Name | Params | Returns | Example | Description |
| :- | :- | :- | :- | :- |
| TestMemberFunction | ? | ? | ? | ? |
| LoadAnim | ? | ? | ? | ? |
| MergeSkin | ? | ? | ? | ? |
| ApplyMesh | ? | ? | ? | ? |
| ReplaceSkinTexture | ? | ? | ? | ? |
| SetSkaterHSV | ? | ? | ? | ? |
| ResetScale | ? | ? | ? | ? |
| ApplyScale | ? | ? | ? | ? |
| SetObjectScale | ? | ? | ? | ? |
| PausePhysics | ? | ? | ? | ? |
| UnPausePhysics | ? | ? | ? | ? |
| DumpEventBuffer | ? | ? | ? | ? |
| SwitchOnShadow | ? | ? | ? | ? |
| SwitchOffShadow | ? | ? | ? | ? |
| AnimEquals | animation name as symbol | **true/false** | `IF AnimEquals MaulForceGrab_Init` | Checks if current animation equals given name. |
| SetException | ? | ? | ? | ? |
| ClearException | ? | ? | ? | ? |
| ClearExceptions | ? | ? | ? | ? |
| ExceptionTriggered | ? | ? | ? | ? |
| GotException | ? | ? | ? | ? |
| SetBalanceTrickParams | ? | ? | ? | ? |
| PlayAnim | Anim = symbol, From = int, to = int (from and to params can hold Current and End values), Speed = float, BlendPeriod = float, cycle (forces anim to loop), wobble (forces anim to play to end, then play backwards to start in a loop), backwards (forces anim to play backwards) | ? | `PlayAnim Anim = MelonGrab From = 20 to = End BlendPeriod = 0.3 Speed = 1.4` | Plays given skater animation with given params. |
| PlaySecondaryAnim | ? | ? | ? | ? |
| StopSecondaryAnim | ? | ? | ? | ? |
| BlendPeriodOut | ? | ? | ? | ? |
| LoopingAnim | ? | ? | ? | ? |
| AnimFinished | none | **true/false** | `IF AnimFinished` | Checks if current animation is finished. Often used for while not finished loops. |
| LeftPressed | ? | ? | ? | ? |
| RightPressed | ? | ? | ? | ? |
| Jump | ? | ? | ? | ? |
| Flipped | ? | ? | ? | ? |
| Crouched | ? | ? | ? | ? |
| OnGround | ? | ? | ? | ? |
| InAir | ? | ? | ? | ? |
| OnWall | ? | ? | ? | ? |
| OnLip | ? | ? | ? | ? |
| OnRail | ? | ? | ? | ? |
| InBail | ? | ? | ? | ? |
| NotInBail | ? | ? | ? | ? |
| IsInBail | ? | ? | ? | ? |
| PlayBonkSound | ? | ? | ? | ? |
| PlayCessSound | ? | ? | ? | ? |
| PlayLandSound | ? | ? | ? | ? |
| PlayJumpSound | ? | ? | ? | ? |
| SpeedLessThan | ? | ? | ? | ? |
| SpeedGreaterThan | ? | ? | ? | ? |
| SpeedEquals | ? | ? | ? | ? |
| Braking | ? | ? | ? | ? |
| BrakingOn | ? | ? | ? | ? |
| BrakingOff | ? | ? | ? | ? |
| CanKick | ? | ? | ? | ? |
| CanKickOn | ? | ? | ? | ? |
| CanKickOff | ? | ? | ? | ? |
| ForceAutokickOn | ? | ? | ? | ? |
| ForceAutokickOff | ? | ? | ? | ? |
| RestoreAutokick | ? | ? | ? | ? |
| AutoKickIsOff | ? | ? | ? | ? |
| DoCarPlantBoost | ? | ? | ? | ? |
| WaitAnim | ? | ? | ? | ? |
| FrameIs | **int** | **true/false** | `IF FrameIs 10` | Checks whether current animation frame equals the given number. |
| BashOn | ? | ? | ? | ? |
| BashOff | ? | ? | ? | ? |
| SetTrickName | ? | ? | ? | ? |
| SetTrickScore | ? | ? | ? | ? |
| Display | ? | ? | ? | ? |
| EnableDisplayFlip | ? | ? | ? | ? |
| DisableDisplayFlip | ? | ? | ? | ? |
| Flip | ? | ? | ? | ? |
| Rotate | ? | ? | ? | ? |
| BoardRotate | ? | ? | ? | ? |
| NoSpin | ? | ? | ? | ? |
| CanSpin | ? | ? | ? | ? |
| Move | ? | ? | ? | ? |
| SetSpeed | ? | ? | ? | ? |
| OrientToNormal | ? | ? | ? | ? |
| Held | ? | ? | ? | ? |
| Released | ? | ? | ? | ? |
| HeldLongerThan | ? | ? | ? | ? |
| Debounce | ? | ? | ? | ? |
| DoNextTrick | ? | ? | ? | ? |
| ClearTricksFrom | ? | ? | ? | ? |
| SetQueueTricks | ? | ? | ? | ? |
| ClearTrickQueue | ? | ? | ? | ? |
| UseGrindEvents | ? | ? | ? | ? |
| DoNextManualTrick | ? | ? | ? | ? |
| SetManualTricks | ? | ? | ? | ? |
| ClearManualTrick | ? | ? | ? | ? |
| SetExtraGrindTricks | ? | ? | ? | ? |
| ClearExtraGrindTrick | ? | ? | ? | ? |
| AirTimeLessThan | **int**, optional units: second, seconds, possibly frames | **true/false** | `IF AirTimeLessThan 2 seconds` | Checks if skater air time is less than given value. |
| AirTimeGreaterThan | **int**, accepts units after: second, seconds, possibly frames | **true/false** | `IF AirTimeGreaterThan 2 seconds` | Checks if skater air time is greater than given value. |
| backwards | ? | ? | ? | ? |
| ClearPanel_Landed | ? | ? | ? | ? |
| ClearPanel_Bailed | ? | ? | ? | ? |
| FlipAfter | ? | ? | ? | ? |
| RotateAfter | ? | ? | ? | ? |
| BoardRotateAfter | ? | ? | ? | ? |
| TriggerType | ? | ? | ? | ? |
| KillSkater | ? | ? | ? | ? |
| FlipAndRotate | ? | ? | ? | ? |
| DoBalanceTrick | ? | ? | ? | ? |
| StopBalanceTrick | ? | ? | ? | ? |
| SwitchOffBalanceMeter | ? | ? | ? | ? |
| SwitchOnBalanceMeter | ? | ? | ? | ? |
| StartBalanceTrick | ? | ? | ? | ? |
| StateInfoOn | ? | ? | ? | ? |
| StateInfoOff | ? | ? | ? | ? |
| SetState | ? | ? | ? | ? |
| SetExceptionThatPreservesBalanceTrick | ? | ? | ? | ? |
| ClearEventBuffer | ? | ? | ? | ? |
| DisablePlayerInput | ? | ? | ? | ? |
| EnablePlayerInput | ? | ? | ? | ? |
| StartGap | ? | ? | ? | ? |
| EndGap | ? | ? | ? | ? |
| StartGapTrick | ? | ? | ? | ? |
| CheckGapTricks | ? | ? | ? | ? |
| ClearGapTricks | ? | ? | ? | ? |
| GotSpecial | ? | ? | ? | ? |
| SetRailSound | ? | ? | ? | ? |
| SetRollingFriction | ? | ? | ? | ? |
| SetSpecialFriction | ? | ? | ? | ? |
| InNollie | ? | ? | ? | ? |
| NollieOn | ? | ? | ? | ? |
| NollieOff | ? | ? | ? | ? |
| EndOfRunDone | ? | ? | ? | ? |
| DuplicateTrigger | ? | ? | ? | ? |
| SparksOn | ? | ? | ? | ? |
| SparksOff | ? | ? | ? | ? |
| IsGrind | ? | ? | ? | ? |
| Vibrate | ? | ? | ? | ? |
| DoingTrick | ? | ? | ? | ? |
| BailOn | ? | ? | ? | ? |
| BailOff | ? | ? | ? | ? |
| BailIsOn | ? | ? | ? | ? |
| RemoveXEvents | ? | ? | ? | ? |
| YawBetween | ? | ? | ? | ? |
| PitchGreaterThan | ? | ? | ? | ? |
| AbsolutePitchGreaterThan | **int** | **true/false** | `IF AbsolutePitchGreaterThan 60` | Checks if skater absolute pitch is greater than given value. |
| RollGreaterThan | ? | ? | ? | ? |
| YawingLeft | ? | ? | ? | ? |
| YawingRight | ? | ? | ? | ? |
| PitchingForward | ? | ? | ? | ? |
| PitchingBackward | ? | ? | ? | ? |
| RollingLeft | ? | ? | ? | ? |
| RollingRight | ? | ? | ? | ? |
| SwitchOffAtomic | ? | ? | ? | ? |
| SwitchOnAtomic | ? | ? | ? | ? |
| BloodOn | ? | ? | ? | ? |
| BloodOff | ? | ? | ? | ? |
| BloodParticlesOn | ? | ? | ? | ? |
| BloodParticlesOff | ? | ? | ? | ? |
| TweakTrick | ? | ? | ? | ? |
| SetGrindTweak | ? | ? | ? | ? |
| Ledge | ? | ? | ? | ? |
| BadLedge | ? | ? | ? | ? |
| SkateInAble | ? | ? | ? | ? |
| ResetSpin | ? | ? | ? | ? |
| LastSpinWas | ? | ? | ? | ? |
| LandedFromVert | ? | ? | ? | ? |
| SetLandedFromVert | ? | ? | ? | ? |
| ResetLandedFromVert | ? | ? | ? | ? |
| AllowLipNoGrind | ? | ? | ? | ? |
| ClearAllowLipNoGrind | ? | ? | ? | ? |
| NoRailTricks | ? | ? | ? | ? |
| AllowRailTricks | ? | ? | ? | ? |
| SetExtraTricks | ? | ? | ? | ? |
| KillExtraTricks | ? | ? | ? | ? |
| TurnToFaceVelocity | ? | ? | ? | ? |
| OnExceptionRun | ? | ? | ? | ? |
| SetSkaterCamOverride | ? | ? | ? | ? |
| ClearSkaterCamOverride | ? | ? | ? | ? |
| SetExtraPush | ? | ? | ? | ? |
| ShouldMongo | ? | ? | ? | ? |
| Inside | ? | ? | ? | ? |
| SetSlotTrick | ? | ? | ? | ? |
| ChangeProTricks | ? | ? | ? | ? |
| TrickOffObject | ? | ? | ? | ? |
| AdjustBalance | ? | ? | ? | ? |
| SkaterIsNamed | ? | ? | ? | ? |
| AddSkaterToWorld | ? | ? | ? | ? |
| RemoveSkaterFromWorld | ? | ? | ? | ? |
| Obj_PrintDetails | ? | ? | ? | ? |
| Obj_ModelEquals | ? | ? | ? | ? |
| Obj_Flip | ? | ? | ? | ? |
| Obj_PlayStream | ? | ? | ? | ? |
| Obj_StopStream | ? | ? | ? | ? |
| Obj_AttachFrame | ? | ? | ? | ? |
| FollowWaypointPath | ? | ? | ? | ? |
| LookAtNode | ? | ? | ? | ? |
| Obj_WaitForStreamAvailable | ? | ? | ? | ? |
| Obj_WaitForStreamToStart | ? | ? | ? | ? |
| Obj_WaitStreamFinished | ? | ? | ? | ? |
| Obj_ShadowOn | ? | ? | ? | ? |
| Obj_ShadowOff | ? | ? | ? | ? |
| RunAnim | ? | ? | ? | ? |
| CycleAnim | ? | ? | ? | ? |
| Obj_WaitRotate | ? | ? | ? | ? |
| Obj_WaitAnimFinished | ? | ? | ? | ? |
| Obj_WaitMove | ? | ? | ? | ? |
| Obj_StopMoving | ? | ? | ? | ? |
| Obj_StopRotating | ? | ? | ? | ? |
| Obj_StopMovingAndRotating | ? | ? | ? | ? |
| Obj_PlaySound | ? | ? | ? | ? |
| Obj_AdjustSound | ? | ? | ? | ? |
| Obj_StopSound | ? | ? | ? | ? |
| Obj_SetSound | ? | ? | ? | ? |
| Obj_Rotate | ? | ? | ? | ? |
| Obj_RotX | ? | ? | ? | ? |
| Obj_RotY | ? | ? | ? | ? |
| Obj_RotZ | ? | ? | ? | ? |
| Obj_StorePos | ? | ? | ? | ? |
| Obj_StoreNode | ? | ? | ? | ? |
| Obj_LookAtNodeStored | ? | ? | ? | ? |
| Obj_LookAtNodeLinked | ? | ? | ? | ? |
| Obj_LookAtPosStored | ? | ? | ? | ? |
| Obj_MoveToPosStored | ? | ? | ? | ? |
| Obj_RandomPathMode | ? | ? | ? | ? |
| Obj_FollowPathStored | ? | ? | ? | ? |
| Obj_LookAtNode | ? | ? | ? | ? |
| Obj_LookAtPos | ? | ? | ? | ? |
| Obj_LookAtRelPos | ? | ? | ? | ? |
| Obj_LookAtObject | ? | ? | ? | ? |
| Obj_MoveToLink | ? | ? | ? | ? |
| Obj_MoveToNode | ? | ? | ? | ? |
| Obj_MoveToPos | ? | ? | ? | ? |
| Obj_MoveToRelPos | ? | ? | ? | ? |
| Obj_IsMoving | ? | ? | ? | ? |
| Obj_IsRotating | ? | ? | ? | ? |
| Obj_SetConstantHeight | ? | ? | ? | ? |
| Obj_FollowPath | ? | ? | ? | ? |
| Obj_FollowPathLinked | ? | ? | ? | ? |
| Obj_SetPathVelocity | ? | ? | ? | ? |
| Obj_SetPathAcceleration | ? | ? | ? | ? |
| Obj_SetPathDeceleration | ? | ? | ? | ? |
| Obj_SetPathMinStopVel | ? | ? | ? | ? |
| Obj_StopAlongPath | ? | ? | ? | ? |
| Obj_StartAlongPath | ? | ? | ? | ? |
| Obj_SetPathTurnDist | ? | ? | ? | ? |
| Obj_SetGroundOffset | ? | ? | ? | ? |
| Obj_PlayAnim | ? | ? | ? | ? |
| Obj_SetAnimCycleMode | ? | ? | ? | ? |
| Obj_AnimEquals | ? | ? | ? | ? |
| Obj_StickToGround | ? | ? | ? | ? |
| Obj_PathHeading | ? | ? | ? | ? |
| Obj_AnimComplete | ? | ? | ? | ? |
| Obj_SetException | ? | ? | ? | ? |
| Obj_ClearException | ? | ? | ? | ? |
| Obj_ClearExceptions | ? | ? | ? | ? |
| Obj_ExceptionTriggered | ? | ? | ? | ? |
| Obj_GotException | ? | ? | ? | ? |
| Obj_EnableExceptions | ? | ? | ? | ? |
| Obj_DisableExceptions | ? | ? | ? | ? |
| Die | ? | ? | ? | ? |
| Obj_SetInnerRadius | ? | ? | ? | ? |
| Obj_SetOuterRadius | ? | ? | ? | ? |
| Obj_FlagSet | ? | ? | ? | ? |
| Obj_FlagNotSet | ? | ? | ? | ? |
| Obj_SetFlag | ? | ? | ? | ? |
| Obj_ClearFlag | ? | ? | ? | ? |
| Obj_SpawnScript | ? | ? | ? | ? |
| Obj_KillSpawnedScript | ? | ? | ? | ? |
| Obj_SwitchScript | ? | ? | ? | ? |
| Obj_Visible | ? | ? | ? | ? |
| Obj_Invisible | ? | ? | ? | ? |
| Obj_ObjectInRadius | ? | ? | ? | ? |
| Obj_ObjectNotInRadius | ? | ? | ? | ? |
| Obj_ObjectInRect | ? | ? | ? | ? |
| Obj_ObjectNotInRect | ? | ? | ? | ? |
| Obj_VarSet | ? | ? | ? | ? |
| Obj_VarPrintf | ? | ? | ? | ? |
| Obj_VarPrint | ? | ? | ? | ? |
| Obj_VarInc | ? | ? | ? | ? |
| Obj_VarDec | ? | ? | ? | ? |
| Obj_VarAdd | ? | ? | ? | ? |
| Obj_VarSub | ? | ? | ? | ? |
| Obj_VarNeg | ? | ? | ? | ? |
| Obj_VarLE | ? | ? | ? | ? |
| Obj_VarLT | ? | ? | ? | ? |
| Obj_VarGE | ? | ? | ? | ? |
| Obj_VarGT | ? | ? | ? | ? |
| Obj_VarEQ | ? | ? | ? | ? |
| Obj_VarNE | ? | ? | ? | ? |
| Obj_VarAND | ? | ? | ? | ? |
| Obj_ApplyScaling | ? | ? | ? | ? |
| Obj_EnableScaling | ? | ? | ? | ? |
| Obj_DisableScaling | ? | ? | ? | ? |
| Obj_SetColor | ? | ? | ? | ? |
| Ped_AvoidSkater | ? | ? | ? | ? |
| BouncyObj_PlayerCollisionOn | ? | ? | ? | ? |
| BouncyObj_PlayerCollisionOff | ? | ? | ? | ? |
| BouncyObj_Go | ? | ? | ? | ? |
| MoveToRandomRestart | ? | ? | ? | ? |
# More Info
| Name | Checksum | Address | References |
| :- | :- | :- | :- |
| Wait | 0x82117C1A | 0x00413830 | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L854) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L154) [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L37) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L21) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L3) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L329) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L129) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L85) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L415) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L374) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L20) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L178) ajc_scripts.qb Line 191 alf_scripts.qb Line 198 bdj_pedscripts.qb Line 112 bdj_scripts.qb Line 48 boardselect.qb Line 15 cheats.qb Line 219 cjr_scripts.qb Line 61 comp_scripts.qb Line 48 cpf_scripts.qb Line 40 goal_scripts.qb Line 58 grindscripts.qb Line 215 horse.qb Line 41 jku_scripts.qb Line 76 js_scripts.qb Line 188 judges.qb Line 32 liptricks.qb Line 83 memcard.qb Line 62 memcardmessages.qb Line 12 movies.qb Line 131 object.qb Line 24 records.qb Line 15 sk3_pedscripts.qb Line 203 skutils.qb Line 68 tutorials.qb Line 13  |
| PrintStruct | 0xBE304E86 | 0x00418180 | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L128) liptricks.qb Line 128 promenu.qb Line 11 protricks.qb Line 142  |
| Printf | 0x2DE8C60E | 0x00418190 | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L9) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L50) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L8) [gamemode.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gamemode.q#L5) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L67) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L230) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L2) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L19) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L793) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L70) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L14) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L209) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L19) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L182) [skater_sfx.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/skater_sfx.q#L114) camera.qb Line 18 casmenu.qb Line 49 cheats.qb Line 56 comp_scripts.qb Line 197 debugmenu.qb Line 62 dialogbox.qb Line 6 frontend.qb Line 18 goal_scripts.qb Line 1945 grindscripts.qb Line 35 horse.qb Line 131 js_scripts.qb Line 260 judges.qb Line 35 keyboard.qb Line 8 liptricks.qb Line 170 memcard.qb Line 17 park_ed.qb Line 61 promenu.qb Line 23 protricks.qb Line 149 records.qb Line 124 skutils.qb Line 4 trickmenu.qb Line 93  |
| SetHackFlag | 0xD7C4D47D | 0x00418200 | None |
| HackFlagIsSet | 0x934D4C7E | 0x00418230 | None |
| SetCurrentSkaterProfile | 0xBF7CDB84 | 0x00418240 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L254)  |
| CurrentSkaterProfileIs | 0x22EA2FB0 | 0x004182D0 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L384) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L98) boardselect.qb Line 30 casmenu.qb Line 15 frontendcamanims.qb Line 2 memcard.qb Line 405 promenu.qb Line 43 trickmenu.qb Line 66  |
| AddSkaterProfile | 0xDE21B2F | 0x00418360 | skater_profile.qb Line 58  |
| SyncPlayer2Profile | 0x8E7EFE67 | 0x004183E0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L335) promenu.qb Line 44  |
| EnableSkaterRotation | 0x6C32450F | 0x00418450 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L253) boardselect.qb Line 99 trickmenu.qb Line 108  |
| DisableSkaterRotation | 0xA46CE145 | 0x004184A0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L259) boardselect.qb Line 11 trickmenu.qb Line 102  |
| ResetSkaterRotation | 0xF557D3C3 | 0x004184F0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L258) boardselect.qb Line 27 trickmenu.qb Line 101  |
| SetSkaterRotationPad | 0x22BB1A34 | 0x00418560 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L334)  |
| LoadLevelGeometry | 0x4634C9D2 | 0x00418690 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L189) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L218) models.qb Line 5  |
| LoadNodeArray | 0xAAD6C3C7 | 0x00419C60 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L190)  |
| ReLoadNodeArray | 0xD4D50CDB | 0x00419D50 | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L13)  |
| ParseNodeArray | 0x52B5D59F | 0x00419870 | None |
| SetRenderModeCPU | 0x19AE22B8 | 0x00419D70 | None |
| SetRenderModeVU | 0x85CBDB78 | 0x00419DE0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L174) jku_scripts.qb Line 12 park_ed.qb Line 65  |
| SetBackgroundColor | 0x22241BA0 | 0x00419E50 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L36) jku_scripts.qb Line 16 models.qb Line 18 park_ed.qb Line 66  |
| SetBSPAmbientColor | 0x8F745242 | 0x00419F20 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L197) jku_scripts.qb Line 23 models.qb Line 19 park_ed.qb Line 67  |
| SetDFFAmbientColor | 0x5B7DADB6 | 0x0041A010 | lights.qb Line 15 models.qb Line 20 park_ed.qb Line 68  |
| SetDFFDirectColor | 0x33369165 | 0x0041A100 | lights.qb Line 6  |
| SetDFFDirectRotation | 0x235ABC5C | 0x00431200 | lights.qb Line 7  |
| SetDFFDirectActive | 0x7D47BC5D | 0x00431340 | lights.qb Line 8  |
| SetDynamicLightModulationFactor | 0x71C7B74B | 0x0041A210 | lights.qb Line 16  |
| SetClippingDistances | 0x3E8AE7E7 | 0x0041A2E0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L35) alf_scripts.qb Line 83 jku_scripts.qb Line 15 park_ed.qb Line 69  |
| SetTrivialFarZClip | 0x1F64C5F0 | 0x0041A400 | None |
| SetWorldSize | 0x2A214DDF | 0x0041B890 | None |
| SetMovementVelocity | 0xE3CB715C | 0x0041B920 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L140)  |
| SetRotateVelocity | 0x683E17D2 | 0x0041B9B0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L141)  |
| SkaterLastScoreLandedGreaterThan | 0xD4EFB7A0 | 0x0041C540 | alf_scripts.qb Line 3508 bdj_scripts.qb Line 2993 cpf_scripts.qb Line 3541 sk3_pedscripts.qb Line 562 tutorials.qb Line 732  |
| SkaterLastScoreLandedLessThan | 0x2F030DD | 0x0041C630 | None |
| SkaterTotalScoreGreaterThan | 0xF6C80F5A | 0x0041C660 | None |
| SkaterTotalScoreLessThan | 0xF2FB29E3 | 0x0041C6A0 | None |
| SkaterCurrentScorePotGreaterThan | 0xE565465B | 0x0041C6E0 | alf_scripts.qb Line 3482 bdj_scripts.qb Line 2990 cpf_scripts.qb Line 3519 sk3_pedscripts.qb Line 211  |
| SkaterCurrentScorePotLessThan | 0x68D03599 | 0x0041C720 | bdj_pedscripts.qb Line 100 cpf_scripts.qb Line 689 sk3_pedscripts.qb Line 1301  |
| SkaterSpeedGreaterThan | 0x26AAB957 | 0x0041C380 | sk3_pedscripts.qb Line 845  |
| SkaterSpeedLessThan | 0x4C127916 | 0x0041C460 | cpf_scripts.qb Line 1496 sk3_pedscripts.qb Line 842  |
| ToggleAlwaysSpecial | 0x8546AC84 | 0x0041C2B0 | None |
| OnReload | 0x5BE5CACF | 0x004259F0 | None |
| ResetEngine | 0x159074CC | 0x0041BA40 | debugmenu.qb Line 8  |
| ResetSkaters | 0x2BED17BB | 0x0041BAB0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L138) movies.qb Line 163  |
| SetVideoMode | 0xCFEEFAF7 | 0x0041BE70 | None |
| ToggleMetrics | 0x76E6952 | 0x0041BB20 | cheats.qb Line 187 debugmenu.qb Line 2  |
| ToggleVRAMViewer | 0xF952B12C | 0x0041BC00 | debugmenu.qb Line 5  |
| ToggleLightViewer | 0x64199F06 | 0x0041BE00 | debugmenu.qb Line 47  |
| DumpVRAMUsage | 0xD8F7FFC | 0x0041BC60 | debugmenu.qb Line 11  |
| SetVRAMPackContext | 0x2A704C3E | 0x0041D3F0 | None |
| ToggleImageViewer | 0x77366F62 | 0x0041BCD0 | iviewer.qb Line 2  |
| ToggleSkater | 0x200E221C | 0x0041BFA0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L49) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L118) casmenu.qb Line 36 memcard.qb Line 243  |
| ReloadCurrentSkater | 0x9079E9A9 | 0x0041C040 | casmenu.qb Line 38  |
| ViewSkaterModel | 0xCE1908AD | 0x0041C0C0 | models.qb Line 14  |
| RemoveAllSkaters | 0xA4F8F1E5 | 0x0041C130 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L48) casmenu.qb Line 35 memcard.qb Line 242 models.qb Line 13  |
| Cleanup | 0x35B7CB26 | 0x0041D120 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L516) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L21) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L48) models.qb Line 3 movies.qb Line 140  |
| debugrendermode | 0x70CCD956 | 0x004259F0 | debugmenu.qb Line 14  |
| debugtoggletextureupload | 0x343A1E85 | 0x004259F0 | debugmenu.qb Line 29  |
| debugtoggletexturedraw | 0x54CD2618 | 0x004259F0 | debugmenu.qb Line 32  |
| debugtogglepointdraw | 0xEE07B8F6 | 0x004259F0 | debugmenu.qb Line 35  |
| debugrendertest1 | 0x9B5BBB50 | 0x004259F0 | debugmenu.qb Line 38  |
| debugrendertest2 | 0x252EAEA | 0x004259F0 | debugmenu.qb Line 41  |
| IsZero | 0x552EB45F | 0x00413930 | None |
| IntegerEquals | 0x937E192A | 0x00413960 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L427) cheats.qb Line 15 promenu.qb Line 14  |
| ChecksumEquals | 0x940CDE9C | 0x004139B0 | keyboard.qb Line 43  |
| StringEquals | 0x99324B5F | 0x00413A00 | casmenu.qb Line 377  |
| ArrayContains | 0xC42CE128 | 0x00413A60 | casmenu.qb Line 372  |
| KenTest1 | 0xB0BCBAEC | 0x004259F0 | None |
| KenTest2 | 0x29B5EB56 | 0x004259F0 | None |
| CustomSkaterFilenameDefined | 0xEA74BA38 | 0x00413B60 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L40) memcard.qb Line 189  |
| GetCustomSkaterFilename | 0x60F6286 | 0x00413C30 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L41) memcard.qb Line 235  |
| CurrentSkaterIsPro | 0xE3746CCA | 0x00413CF0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L38) memcard.qb Line 155  |
| EnableEvent | 0x4AA03749 | 0x00413E50 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L420) cheats.qb Line 259 memcard.qb Line 35  |
| DisableEvent | 0xA9EC8F22 | 0x00413E70 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L379) cheats.qb Line 223 memcard.qb Line 32  |
| EditingPark | 0x57AC1698 | 0x00413E90 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L201)  |
| GetParkName | 0x21E80D08 | 0x00413F10 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L709) memcard.qb Line 862  |
| ParkEditorThemeWasSwitched | 0xCD5C8090 | 0x00414020 | memcard.qb Line 945  |
| GetGoalsCompleted | 0x427AB218 | 0x00414080 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L725)  |
| GetNextLevelRequirements | 0x8F730F1F | 0x00414250 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L820)  |
| MenuIsShown | 0x12608303 | 0x00414410 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L74) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L305) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L388) jku_scripts.qb Line 229 memcard.qb Line 57 promenu.qb Line 13  |
| MenuIsSelected | 0x51FEE1E5 | 0x00414540 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L239)  |
| DecksAreSpinning | 0xC3D4D9D4 | 0x00414670 | boardselect.qb Line 132  |
| InitializeMemCardFilesMenu | 0x7F12F61D | 0x00414710 | memcardmenu.qb Line 8  |
| SetUpFilesMenu | 0xE3273C1F | 0x0044E860 | memcard.qb Line 482  |
| NoFiles | 0x80AF1DF2 | 0x0044E880 | memcard.qb Line 486  |
| FilesMenuIsSave | 0x856C764E | 0x0044E8A0 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L436)  |
| EnoughRoomOnCard | 0x4E620891 | 0x00414720 | None |
| MemCardFileExists | 0xD0689CB5 | 0x00414950 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L25) memcard.qb Line 124  |
| DeleteMemCardFile | 0x456828E1 | 0x00414A70 | memcard.qb Line 199  |
| FormatCard | 0xBFE8CB3C | 0x00414B80 | memcard.qb Line 88 skutils.qb Line 276  |
| CardIsInSlot | 0x2F18527E | 0x00414C10 | memcard.qb Line 48  |
| CardIsFormatted | 0x52BB1E5 | 0x00414CA0 | memcard.qb Line 120  |
| SaveFailedDueToInsufficientSpace | 0x2A18E6DF | 0x00414D40 | memcardmessages.qb Line 55  |
| CreateDialogBox | 0x7FD75E43 | 0x00415EF0 | None |
| SaveToMemoryCard | 0x7ABBCF77 | 0x00414FA0 | memcard.qb Line 185  |
| LoadFromMemoryCard | 0x676E5745 | 0x00415880 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L28) memcard.qb Line 222  |
| ForEachIn | 0xC9BAFEBA | 0x00416130 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L390) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L294) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L216) [skater_sfx.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/skater_sfx.q#L99) cas.qb Line 27 casmenu.qb Line 112 debugmenu.qb Line 63 keyboard.qb Line 26 park_ed.qb Line 23 skater_profile.qb Line 55 skutils.qb Line 256  |
| UpdateWheelColor | 0x9D158304 | 0x00416250 | boardselect.qb Line 122  |
| ApplyChangeGamma | 0xD4C241A8 | 0x004259F0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L362)  |
| MoveMenu | 0x7C255A9E | 0x00416400 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L18) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L244) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L2) casmenu.qb Line 16 promenu.qb Line 33 trickmenu.qb Line 67  |
| AttemptMenuSelect | 0xDDD864F2 | 0x00416560 | casmenu.qb Line 99  |
| MakeMenuZoomOn | 0x2D67C4E9 | 0x00416670 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L968)  |
| MakeMenuPopOffScreen | 0xEBF09105 | 0x00416730 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L943)  |
| DisplayCorrectDeckSet | 0xCA83DDE3 | 0x004167F0 | boardselect.qb Line 105  |
| UpdateCareerInfoMenu | 0xA07104AD | 0x00416890 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L958)  |
| UpdateSliderInfoMenu | 0x3DEBCE8D | 0x00416DD0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L993)  |
| GotParam | 0xCF66717B | 0x00416F20 | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L804) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L105) [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L30) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L591) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L354) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L50) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L62) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L316) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L184) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L4) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L91) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L222) ajc_scripts.qb Line 1323 bdj_scripts.qb Line 2129 cas.qb Line 3 casmenu.qb Line 34 comp_scripts.qb Line 196 cpf_scripts.qb Line 311 goal_scripts.qb Line 390 grindscripts.qb Line 8 horse.qb Line 81 iniskater.qb Line 78 keyboard.qb Line 21 liptricks.qb Line 53 memcard.qb Line 440 models.qb Line 2 movies.qb Line 130 park_ed.qb Line 17 sk3_pedscripts.qb Line 41 skutils.qb Line 81 tutorials.qb Line 82  |
| LaunchCommand | 0xE2280308 | 0x00416F50 | menu.qb Line 2  |
| JumpToScript | 0xE5278AA2 | 0x00417FD0 | skutils.qb Line 65  |
| GotoPreserveParams | 0xB557CABF | 0x00418030 | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L881) ajc_scripts.qb Line 393 alf_scripts.qb Line 3474 bdj_pedscripts.qb Line 162 cpf_scripts.qb Line 727 memcard.qb Line 50 sk3_pedscripts.qb Line 139 tutorials.qb Line 738  |
| GotoRandomScript | 0xC2697F40 | 0x00418110 | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L14) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L150) liptricks.qb Line 238  |
| PreloadModel | 0x2D6FD31C | 0x00418610 | None |
| LaunchPanelMessage | 0xF9F4EF2C | 0x0045B790 | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L790) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L595) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L29) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L3) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L180) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L6) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L861) ajc_scripts.qb Line 857 alf_scripts.qb Line 189 bdj_scripts.qb Line 3024 cjr_scripts.qb Line 302 comp_scripts.qb Line 47 cpf_scripts.qb Line 1310 goal_scripts.qb Line 2347 horse.qb Line 48 js_scripts.qb Line 579 panel.qb Line 9  |
| LaunchLocalPanelMessage | 0x33EF5062 | 0x0045BBB0 | skutils.qb Line 205  |
| KillMessages | 0x39DF0E9A | 0x0045BD70 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L116) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L381) cheats.qb Line 227 goal_scripts.qb Line 118 horse.qb Line 37 movies.qb Line 146 records.qb Line 145 tutorials.qb Line 69  |
| ChangeLocalMessage | 0xF1DD0322 | 0x0045BE20 | goal_scripts.qb Line 2798 judges.qb Line 15 skutils.qb Line 236  |
| LaunchConsoleMessage | 0x64E61B28 | 0x0045BFE0 | goal_scripts.qb Line 2556 park_ed.qb Line 70 skutils.qb Line 277  |
| FireMenuEvent | 0x322B503D | 0x004D25F0 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L24) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L50) boardselect.qb Line 102 casmenu.qb Line 105 memcard.qb Line 23  |
| ToggleViewMode | 0xDD5A3884 | 0x0041CFA0 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L39)  |
| ToggleRenderMode | 0xAB9BD196 | 0x0041D380 | None |
| ScreenShot | 0xA766E1BE | 0x0041D410 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L27)  |
| SetStat | 0xEA8412EC | 0x0041C1A0 | skutils.qb Line 23  |
| LoadFont | 0x3EAD73D2 | 0x004F91D0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L21) frontend.qb Line 33 menutest.qb Line 8  |
| UnloadFont | 0x3CC4D027 | 0x004F9250 | frontend.qb Line 47  |
| LoadSprite | 0xB313DBEC | 0x004202B0 | frontend.qb Line 8  |
| UnloadSprite | 0x95073E2F | 0x00420330 | frontend.qb Line 21  |
| ToggleStats | 0x9D095D9F | 0x0041CA60 | None |
| ToggleMetricItem | 0x36D89318 | 0x0041D020 | skutils.qb Line 44  |
| ToggleMemMetrics | 0x5E0BA48E | 0x0041D0B0 | cheats.qb Line 190  |
| ReplayInit | 0xC821D4EF | 0x004196D0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L211)  |
| SetReplayMode | 0x8C5573E7 | 0x00417040 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L349) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L20) replay.qb Line 6  |
| ReplayModeEquals | 0xD152EBFD | 0x00416FB0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L100) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L198)  |
| LoadCorrectSkaterForReplay | 0x603D65B3 | 0x00419800 | memcard.qb Line 1278  |
| LoadSound | 0x2A621572 | 0x004178C0 | [terrain.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/terrain.q#L45) [skater_sfx.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/skater_sfx.q#L105) ajc_scripts.qb Line 41 alf_scripts.qb Line 5 bdj_scripts.qb Line 144 cjr_scripts.qb Line 5 cpf_scripts.qb Line 401 horse.qb Line 149 jku_scripts.qb Line 2 js_scripts.qb Line 5 park_ed.qb Line 72 soundtest.qb Line 2 tutorials.qb Line 35  |
| PlaySound | 0x5151B2B1 | 0x00417BD0 | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L858) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L117) [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L186) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L131) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L427) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L71) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L4) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L40) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L250) alf_scripts.qb Line 196 bdj_scripts.qb Line 1487 cheats.qb Line 333 cjr_scripts.qb Line 205 comp_scripts.qb Line 50 cpf_scripts.qb Line 38 goal_scripts.qb Line 172 grindscripts.qb Line 213 horse.qb Line 3 js_scripts.qb Line 264 liptricks.qb Line 130 menusounds.qb Line 2 park_ed.qb Line 93 sfxmenu.qb Line 32 skutils.qb Line 20 soundtest.qb Line 3 tutorials.qb Line 257  |
| SetSfxReverb | 0xA0370410 | 0x00417CB0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L43) alf_scripts.qb Line 59  |
| SetSfxVolume | 0x1AAD111 | 0x00417480 | None |
| SetSfxDropoff | 0xD9BEDFA3 | 0x00417D90 | None |
| SetTerrainSfxProperties | 0x624CE8D6 | 0x00417E80 | [terrain.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/terrain.q#L115)  |
| SetTerrainParticleProperties | 0x95EAC7BE | 0x00417E40 | [terrain.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/terrain.q#L356)  |
| SetMusicVolume | 0xB3762806 | 0x00417510 | None |
| PlayTrack | 0x7F3C8993 | 0x00417BA0 | None |
| SkipMusicTrack | 0x26D49561 | 0x00417810 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L234) sfxmenu.qb Line 2  |
| PauseMusic | 0xCB5D990A | 0x00417560 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L6) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L119) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L23) alf_scripts.qb Line 99 casmenu.qb Line 335 goal_scripts.qb Line 133 jku_scripts.qb Line 205 judges.qb Line 18 sfxmenu.qb Line 21 tutorials.qb Line 4  |
| StopMusic | 0x856E6FB1 | 0x00417550 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L22) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L515) casmenu.qb Line 323  |
| SetMusicMode | 0xDA248D05 | 0x00417820 | sfxmenu.qb Line 5  |
| SetRandomMode | 0x240D1FA7 | 0x00417860 | sfxmenu.qb Line 11  |
| LoadMusicHeader | 0xE5DBF115 | 0x004175C0 | None |
| LoadStreamHeader | 0x94FED555 | 0x00417620 | ajc_scripts.qb Line 40 alf_scripts.qb Line 4 bdj_scripts.qb Line 143 cjr_scripts.qb Line 3 cpf_scripts.qb Line 400 jku_scripts.qb Line 54 js_scripts.qb Line 4 tutorials.qb Line 34  |
| StreamIsAvailable | 0xBC34A662 | 0x00417680 | jku_scripts.qb Line 250  |
| AddMusicTrack | 0xD4CAEC3B | 0x00417760 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L128) [skater_sfx.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/skater_sfx.q#L120) jku_scripts.qb Line 204  |
| ClearMusicTrackList | 0x1D337C10 | 0x004177E0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L24)  |
| LoadStream | 0x76E7EA6E | 0x00417A20 | None |
| PlayStream | 0x74F14AC3 | 0x00417AD0 | alf_scripts.qb Line 506 bdj_scripts.qb Line 107 cheats.qb Line 229 cjr_scripts.qb Line 786 cpf_scripts.qb Line 8 goal_scripts.qb Line 1294 jku_scripts.qb Line 251 tutorials.qb Line 50  |
| StopStream | 0x8CC4648 | 0x00417B70 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L516) alf_scripts.qb Line 753 bdj_pedscripts.qb Line 104 bdj_scripts.qb Line 39 casmenu.qb Line 322 cpf_scripts.qb Line 7 goal_scripts.qb Line 1997 jku_scripts.qb Line 349 sk3_pedscripts.qb Line 1756 tutorials.qb Line 68  |
| PauseStream | 0x54311FBA | 0x00417590 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L7) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L122) casmenu.qb Line 336 cheats.qb Line 228 comp_scripts.qb Line 282 goal_scripts.qb Line 134 jku_scripts.qb Line 206 sfxmenu.qb Line 20 tutorials.qb Line 232  |
| PlayMovie | 0xB481835A | 0x00417890 | movies.qb Line 129  |
| ReadNewExceptions | 0xF33167CE | 0x0041D4A0 | None |
| SetGameType | 0xD6F4A573 | 0x0043A1A0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L36) [gamemode.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gamemode.q#L3) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L4) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L28) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L54) park_ed.qb Line 48 skutils.qb Line 126  |
| TestGameType | 0x8D19975C | 0x0043A220 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L212) skutils.qb Line 132  |
| TestRequestedGameType | 0x3C9D544B | 0x0043A2B0 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L107) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L840) memcard.qb Line 386  |
| ChangeLevel | 0x5BE70A4C | 0x0043A320 | [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L37) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L291)  |
| LaunchLevel | 0x8DF7F1F0 | 0x0043A4C0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L113) park_ed.qb Line 60  |
| RequestLevel | 0x4797640D | 0x0043A530 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L103)  |
| SetGameState | 0xFA75AF6E | 0x0043A710 | [gamemode.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gamemode.q#L4) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L5) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L9) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L119) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L58) skutils.qb Line 130  |
| Retry | 0xD11FAE1C | 0x0043A610 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L24) replay.qb Line 10  |
| ResetLevel | 0xCF17872F | 0x0043A690 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L214)  |
| Create | 0x70291F04 | 0x00419200 | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L251) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L224) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L184) ajc_scripts.qb Line 195 alf_scripts.qb Line 90 bdj_scripts.qb Line 81 cjr_scripts.qb Line 173 comp_scripts.qb Line 285 cpf_scripts.qb Line 4 goal_scripts.qb Line 590 jku_scripts.qb Line 77 js_scripts.qb Line 70 judges.qb Line 295 sk3_pedscripts.qb Line 1926 tutorials.qb Line 79  |
| Kill | 0xF8D6A996 | 0x00419220 | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L4) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L18) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L229) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L187) ajc_scripts.qb Line 76 alf_scripts.qb Line 93 bdj_scripts.qb Line 59 cjr_scripts.qb Line 151 comp_scripts.qb Line 284 cpf_scripts.qb Line 15 goal_scripts.qb Line 130 jku_scripts.qb Line 770 js_scripts.qb Line 35 judges.qb Line 294 tutorials.qb Line 194  |
| Visible | 0x854F17A6 | 0x00419240 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L683) ajc_scripts.qb Line 62 alf_scripts.qb Line 419 bdj_scripts.qb Line 168 cjr_scripts.qb Line 21 cpf_scripts.qb Line 75 jku_scripts.qb Line 61 js_scripts.qb Line 31  |
| Invisible | 0xCB8B5900 | 0x00419260 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L682) alf_scripts.qb Line 547 bdj_scripts.qb Line 34 cjr_scripts.qb Line 326 cpf_scripts.qb Line 71 jku_scripts.qb Line 188 js_scripts.qb Line 44  |
| Shatter | 0xEEC24148 | 0x00419280 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L17) alf_scripts.qb Line 686 bdj_scripts.qb Line 1832 cjr_scripts.qb Line 150 cpf_scripts.qb Line 2513 js_scripts.qb Line 830  |
| ToggleSkaterCamMode | 0x5BC2E214 | 0x0041CAE0 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L4)  |
| PlaySkaterCamAnim | 0xE507281C | 0x0041CBC0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L179) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L8) ajc_scripts.qb Line 519 alf_scripts.qb Line 103 bdj_scripts.qb Line 796 camera.qb Line 8 cjr_scripts.qb Line 159 comp_scripts.qb Line 46 cpf_scripts.qb Line 3454 frontendcamanims.qb Line 3 goal_scripts.qb Line 163 js_scripts.qb Line 787 memcard.qb Line 245  |
| SetSkaterCamAnimSkippable | 0x98C307B0 | 0x0041CCF0 | ajc_scripts.qb Line 531 alf_scripts.qb Line 238 cjr_scripts.qb Line 194 comp_scripts.qb Line 49 cpf_scripts.qb Line 3459 goal_scripts.qb Line 174 js_scripts.qb Line 789  |
| SkaterCamAnimFinished | 0xA8D58645 | 0x0041CDC0 | ajc_scripts.qb Line 537 alf_scripts.qb Line 240 bdj_scripts.qb Line 1427 cjr_scripts.qb Line 162 comp_scripts.qb Line 53 cpf_scripts.qb Line 3461 goal_scripts.qb Line 176 js_scripts.qb Line 791  |
| SkaterCamAnimHeld | 0x51B83D46 | 0x0041CE80 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L334) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L304) boardselect.qb Line 125  |
| SetSkaterCamLerpReductionTimer | 0xEDB89987 | 0x0041CF40 | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L94) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L5) liptricks.qb Line 37  |
| SkaterDebugOn | 0xA5283B23 | 0x0041D530 | None |
| SkaterDebugOff | 0xCECA172C | 0x0041D540 | None |
| IfDebugOn | 0x6296119C | 0x0041D550 | None |
| IfDebugOff | 0x95D3071B | 0x0041D560 | None |
| CD | 0xBA297025 | 0x004259F0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L220) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L373) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L424) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L51) goal_scripts.qb Line 2372 protricks.qb Line 96  |
| NotCD | 0x2B6D7B32 | 0x00404350 | None |
| CasArtist | 0xD420B87 | 0x0041D570 | None |
| NotCasArtist | 0x6D73214C | 0x0041D590 | None |
| SendFlag | 0xCF705E86 | 0x0041D5D0 | ajc_scripts.qb Line 214 alf_scripts.qb Line 416 bdj_scripts.qb Line 1497 cjr_scripts.qb Line 2348 cpf_scripts.qb Line 734 js_scripts.qb Line 1116  |
| ClearFlag | 0x92D8DB50 | 0x0041D5B0 | alf_scripts.qb Line 360 cjr_scripts.qb Line 588 cpf_scripts.qb Line 2015  |
| QueryFlag | 0x8188DA83 | 0x0041D5F0 | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L398) ajc_scripts.qb Line 305 cjr_scripts.qb Line 2343 cpf_scripts.qb Line 168 sk3_pedscripts.qb Line 253  |
| SendException | 0x42A31D8 | 0x0041D610 | ajc_scripts.qb Line 203 alf_scripts.qb Line 1164 bdj_scripts.qb Line 2832 cjr_scripts.qb Line 653 sk3_pedscripts.qb Line 567  |
| IsAlive | 0x2712FB96 | 0x0041D660 | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L3) ajc_scripts.qb Line 202 alf_scripts.qb Line 1687 bdj_scripts.qb Line 77 cjr_scripts.qb Line 1588 cpf_scripts.qb Line 3683 sk3_pedscripts.qb Line 252  |
| MakeSkaterGoto | 0xD16453C8 | 0x0041E180 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L10) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L101) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L29) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L31) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1068) ajc_scripts.qb Line 112 alf_scripts.qb Line 1172 bdj_pedscripts.qb Line 101 bdj_scripts.qb Line 805 boardselect.qb Line 60 comp_scripts.qb Line 43 cpf_scripts.qb Line 312 goal_scripts.qb Line 1946 js_scripts.qb Line 589 judges.qb Line 160 sk3_pedscripts.qb Line 1302 tutorials.qb Line 44  |
| MakeSkaterGosub | 0x83B0C2FB | 0x0041E270 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L140) horse.qb Line 132  |
| MenuOnScreen | 0xDA829969 | 0x0044A540 | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L530)  |
| LaunchMenuScreen | 0x7EB27010 | 0x0044A480 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L876) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L14) [gamemode.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gamemode.q#L6) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L11) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L120) skutils.qb Line 133  |
| SetFrontEndPad | 0x302C621C | 0x004259F0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L2) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L268) horse.qb Line 136  |
| UseBothPadsInFrontEnd | 0x9A1E1070 | 0x004259F0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L28) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L299) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L356) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L269) horse.qb Line 167  |
| UseOnePadInFrontEnd | 0x2EE0B3FB | 0x004259F0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L301)  |
| ControllerPressed | 0x92886608 | 0x004173A0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L962) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L370) goal_scripts.qb Line 59 horse.qb Line 36 memcard.qb Line 53 memcardmessages.qb Line 13 tutorials.qb Line 53  |
| ControllerDebounce | 0xB77364D3 | 0x004170E0 | cheats.qb Line 255 goal_scripts.qb Line 63 memcardmessages.qb Line 10  |
| FrontEndSetActive | 0x483BC881 | 0x00415630 | cheats.qb Line 261  |
| FrontEndSetInactive | 0xFB102007 | 0x004156A0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L368) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L344) cheats.qb Line 225  |
| SetScreenMode | 0x8E612A79 | 0x00431150 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L88)  |
| SetScreenModeFromGameMode | 0x55A518C | 0x00424C60 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L150)  |
| SpawnScript | 0x9EB6E336 | 0x0041E360 | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L152) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L14) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L27) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L579) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L9) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L384) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L171) bdj_scripts.qb Line 42 cheats.qb Line 268 cjr_scripts.qb Line 160 comp_scripts.qb Line 302 cpf_scripts.qb Line 195 goal_scripts.qb Line 1244 jku_scripts.qb Line 73 js_scripts.qb Line 26 judges.qb Line 237 memcard.qb Line 84 movies.qb Line 17 records.qb Line 93 skutils.qb Line 211 tutorials.qb Line 540  |
| SpawnSkaterScript | 0xA3DE8F67 | 0x0041E450 | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L860) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L51) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L391) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L382) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L68) alf_scripts.qb Line 1410 bdj_scripts.qb Line 237 boardselect.qb Line 83 cjr_scripts.qb Line 1586 comp_scripts.qb Line 143 cpf_scripts.qb Line 2565 goal_scripts.qb Line 1949 judges.qb Line 19 liptricks.qb Line 60 protricks.qb Line 130 records.qb Line 147 sk3_pedscripts.qb Line 635 tutorials.qb Line 3  |
| KillSpawnedScript | 0xCD0DC02D | 0x0041E560 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L350) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L578) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L267) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L164) bdj_scripts.qb Line 41 cjr_scripts.qb Line 1552 comp_scripts.qb Line 146 cpf_scripts.qb Line 147 goal_scripts.qb Line 1947 judges.qb Line 244 memcard.qb Line 1097 records.qb Line 100 tutorials.qb Line 85  |
| PauseSkaters | 0x15DA80AF | 0x0041E5D0 | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L12) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L44) ajc_scripts.qb Line 520 alf_scripts.qb Line 102 bdj_scripts.qb Line 1413 casmenu.qb Line 337 cjr_scripts.qb Line 157 cpf_scripts.qb Line 3430 goal_scripts.qb Line 120 js_scripts.qb Line 785 movies.qb Line 164  |
| UnPauseSkaters | 0x256D34C1 | 0x0041E6E0 | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L8) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L49) ajc_scripts.qb Line 598 alf_scripts.qb Line 133 bdj_scripts.qb Line 1355 casmenu.qb Line 351 cjr_scripts.qb Line 190 comp_scripts.qb Line 134 cpf_scripts.qb Line 307 goal_scripts.qb Line 98 js_scripts.qb Line 802  |
| PauseSkater | 0xADE62E | 0x0041E7F0 | horse.qb Line 134  |
| UnPauseSkater | 0x2E661C1 | 0x0041E880 | horse.qb Line 135  |
| PauseGame | 0x954F1EEF | 0x0041E910 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L17) goal_scripts.qb Line 1956 horse.qb Line 122 records.qb Line 144  |
| UnPauseGame | 0x589A71DF | 0x0041E980 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L23) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L342) goal_scripts.qb Line 1944 horse.qb Line 126 movies.qb Line 165 records.qb Line 149  |
| PauseClock | 0xB87405D2 | 0x0041E9F0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L43) ajc_scripts.qb Line 512 comp_scripts.qb Line 189  |
| UnPauseClock | 0x9E60E011 | 0x0041EA60 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L240) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L48) ajc_scripts.qb Line 599  |
| ShowClock | 0xC056E7B5 | 0x0041EAD0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L241)  |
| HideClock | 0x6E70CCED | 0x0041EB40 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L102)  |
| ResetClock | 0xEB86F5AE | 0x0041EBB0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L239)  |
| DoFlash | 0x8D245DE6 | 0x0041ECA0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L241) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L135) alf_scripts.qb Line 749 cjr_scripts.qb Line 301 cpf_scripts.qb Line 915 goal_scripts.qb Line 1950  |
| SetCASViewer | 0x1F6EAF08 | 0x0041EF30 | models.qb Line 4  |
| InPreFile | 0x7ADC03F7 | 0x00411610 | casmenu.qb Line 236  |
| LoadPreFile | 0xA7684367 | 0x00411690 | casmenu.qb Line 240 frontend.qb Line 7 park_ed.qb Line 71  |
| UnloadPreFile | 0xA523C488 | 0x00411720 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L200) casmenu.qb Line 224 frontend.qb Line 15 movies.qb Line 126 park_ed.qb Line 76  |
| StartServer | 0x5AFFDC64 | 0x0041EFC0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L10)  |
| SpawnCrown | 0x60830094 | 0x00479E60 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L247)  |
| SpawnCTF | 0xA2DA0B38 | 0x0046DE80 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L254)  |
| SpawnBeachball | 0x1C75A965 | 0x0046CC20 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L264)  |
| SpawnZones | 0xB5300C18 | 0x0047D8C0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L259)  |
| SpawnCompass | 0x8B30188F | 0x00478EB0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L248)  |
| FindServers | 0x130DE32C | 0x004259F0 | None |
| JoinServer | 0xA6E8B538 | 0x0041F100 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L18) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L19)  |
| LeaveServer | 0xEA7E9F3F | 0x0041F090 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L49) tutorials.qb Line 75  |
| SetNetworkMode | 0xD114F517 | 0x0041F270 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L312) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L22)  |
| SetServerMode | 0xE5DAF23 | 0x004211D0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L9) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L5) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L18) skutils.qb Line 123  |
| StartNetworkGame | 0x6CD351C5 | 0x00479010 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L15)  |
| OverrideGameModeOptions | 0x80547B1E | 0x00434630 | [gameoptions.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameoptions.q#L13)  |
| ResetCamera | 0xC6248044 | 0x0041ACA0 | park_ed.qb Line 63  |
| InitializeTrickMenus | 0x8D316F2D | 0x0041AD30 | trickmenu.qb Line 99  |
| UninitializeTrickMenus | 0x3A842D5C | 0x0041AD40 | trickmenu.qb Line 106  |
| PopulateTrickMenus | 0xFFBDA923 | 0x0041AD50 | trickmenu.qb Line 90  |
| InitializeSFXMenus | 0x44D8C7EF | 0x0041AD60 | sfxmenu.qb Line 58  |
| GetValueFromVolume | 0xC714158B | 0x0041AF40 | sfxmenu.qb Line 35  |
| SetSliderValue | 0xC091EA73 | 0x0041B090 | [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L331) sfxmenu.qb Line 38  |
| SetVolumeFromValue | 0x9E1A682D | 0x0041AD70 | sfxmenu.qb Line 29  |
| InitializeCASMenus | 0x97033889 | 0x0041B150 | casmenu.qb Line 212  |
| AttachNewCASEventHandler | 0x9791E717 | 0x0041B160 | casmenu.qb Line 118  |
| UpdateStatsElements | 0x1F8D5DF7 | 0x0041B170 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L921) promenu.qb Line 36  |
| DisableAllCasMenusExcept | 0xA07E6C9F | 0x0041B180 | casmenu.qb Line 250  |
| UpdateStatsUI | 0xA5DB2FFD | 0x0041B1B0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L924)  |
| ResetSkaterProfile | 0x737B2707 | 0x0041B2B0 | casmenu.qb Line 102  |
| ResetDefaultAppearance | 0x34A52B7B | 0x0041B3C0 | casmenu.qb Line 103  |
| ResetDefaultTricks | 0x2A7448F7 | 0x0041B430 | None |
| ResetDefaultStats | 0x94D4AD3C | 0x0041B4A0 | casmenu.qb Line 358  |
| RandomizeAppearance | 0xFC9591CD | 0x0041B510 | casmenu.qb Line 362  |
| PrintCurrentAppearance | 0x6F967F73 | 0x0041B580 | casmenu.qb Line 385  |
| SetNeversoftSkater | 0x193B19E4 | 0x0041B5F0 | casmenu.qb Line 388  |
| CurrentProfileIsLocked | 0xE6732702 | 0x0041B740 | None |
| SetIconTexture | 0xC422FA5E | 0x0041B7C0 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L178)  |
| MemViewToggle | 0xBC9E4D08 | 0x0041F320 | None |
| EnableFog | 0x8F4DDD4F | 0x0041A470 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L34) alf_scripts.qb Line 2220 jku_scripts.qb Line 14  |
| DisableFog | 0x5348D273 | 0x0041A4C0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L302) alf_scripts.qb Line 84  |
| SetFogDistance | 0x55E56963 | 0x0041A510 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L37) alf_scripts.qb Line 2222 jku_scripts.qb Line 17  |
| SetFogColor | 0xB7C6322A | 0x0041A5B0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L38) alf_scripts.qb Line 2221 jku_scripts.qb Line 18  |
| Change | 0xBFA801DF | 0x0042C760 | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1151) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L113) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L32) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L418) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L23) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L60) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L47) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L134) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L67) cheats.qb Line 327 memcard.qb Line 154 memcardmessages.qb Line 107 trickmenu.qb Line 50  |
| PreferenceEquals | 0x7F918B79 | 0x0041AB00 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L592) [gameoptions.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameoptions.q#L43)  |
| SetUIFromPreferences | 0x5AA1483 | 0x0041A670 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L71)  |
| SetUIFromSkaterProfile | 0xC61B2717 | 0x0041A820 | casmenu.qb Line 289  |
| SetPreference | 0xB75C4B7B | 0x0041AAA0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L627) keyboard.qb Line 44  |
| SetPreferencesFromUI | 0x33E554A0 | 0x0041AB70 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L75)  |
| MemPushContext | 0xEB117FD0 | 0x004259F0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L111) movies.qb Line 128 park_ed.qb Line 49 replay.qb Line 7  |
| MemPopContext | 0x3417C307 | 0x0041F330 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L115) movies.qb Line 133 park_ed.qb Line 64 replay.qb Line 9  |
| LoadAndSetTexDict | 0xBB2FA591 | 0x0041F340 | None |
| LoadTexDictModel | 0x522900C2 | 0x0041F3A0 | None |
| SaveTexDict | 0xB569DD4A | 0x0041F430 | None |
| ProfileTasks | 0x444A65E7 | 0x0041F480 | None |
| ToggleConsole | 0x13E70C03 | 0x0041F520 | None |
| UseNetworkPreferences | 0x1A48A09C | 0x0041F590 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L23)  |
| StopAllScripts | 0x25A74774 | 0x0041F6E0 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L20)  |
| SetMenuElementText | 0x830B579C | 0x0041F6F0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L125) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L34) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L710) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L62) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L336) cheats.qb Line 18 park_ed.qb Line 41 sfxmenu.qb Line 24  |
| MakeTextMenuElementStatic | 0xE1735698 | 0x0041F830 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L965) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L380) cheats.qb Line 267 movies.qb Line 5  |
| FirstTimeThisIsCalled | 0xA0667921 | 0x0041F8F0 | [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L32)  |
| VibrationIsOn | 0x5F1F144E | 0x0041F910 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L273)  |
| VibrationOff | 0x50786455 | 0x0041F9C0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L310) cpf_scripts.qb Line 3453  |
| VibrationOn | 0x73CEE124 | 0x0041F970 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L312) cpf_scripts.qb Line 3470  |
| EnableActuators | 0xE5EA6372 | 0x0041FA10 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L303)  |
| AutoKickIsOn | 0x6F0B5715 | 0x0041FAE0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L278)  |
| AutoKickOn | 0x1EEF7085 | 0x0041FB40 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L330)  |
| AutoKickOff | 0xF1C4D6BA | 0x0041FB90 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L328)  |
| SpinTapsAreOn | 0x848F2D13 | 0x0041FBE0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L283)  |
| SpinTapsOn | 0xA483BA67 | 0x0041FC40 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L348)  |
| SpinTapsOff | 0xBF7A3924 | 0x0041FC90 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L346)  |
| ConnectToInternet | 0x2E8D6D21 | 0x0041F600 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L36)  |
| DisconnectFromInternet | 0xCD8FF55 | 0x0041F670 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L39)  |
| InNetGame | 0xA1DA6FE9 | 0x0041FCE0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L18) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L35) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L24) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L49) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L42) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L24) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L14) alf_scripts.qb Line 100 js_scripts.qb Line 30 park_ed.qb Line 51 tutorials.qb Line 781  |
| DumpScripts | 0x251B5A56 | 0x004259F0 | None |
| SetSlomo | 0x7068ADEA | 0x0041FDF0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L958)  |
| SetArenaSize | 0x3514DEE5 | 0x0041FE20 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L28) casmenu.qb Line 339 frontend.qb Line 6 movies.qb Line 135  |
| ToggleNetMetrics | 0xD6C8358D | 0x0041BB90 | cheats.qb Line 339 debugmenu.qb Line 44  |
| LoadNextUnlockedPro | 0x9C7410BE | 0x0041FE30 | promenu.qb Line 34  |
| GetCurrentProDisplayInfo | 0xE38BCDA5 | 0x00420000 | None |
| SetPlayerAppearance | 0x417A0CE5 | 0x00420090 | casmenu.qb Line 46  |
| SetParticleSysVisibility | 0x42A4D7F6 | 0x00420170 | ajc_scripts.qb Line 62 alf_scripts.qb Line 419 bdj_scripts.qb Line 168 cjr_scripts.qb Line 21 cpf_scripts.qb Line 283 jku_scripts.qb Line 61 js_scripts.qb Line 31  |
| TogglePlayerNames | 0xE41BC26A | 0x00420240 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L145) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L201)  |
| SetCurrentGameType | 0xE46F078D | 0x004203C0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L37) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L376) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L7)  |
| DumpNetMessageStats | 0x31E0F323 | 0x00420430 | None |
| NotifyBailDone | 0x31F25B8B | 0x00421250 | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L418) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L4)  |
| DisplayLoadingScreen | 0xD02E396F | 0x00421300 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L22) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L52) movies.qb Line 157 park_ed.qb Line 55 replay.qb Line 8  |
| HideLoadingScreen | 0x15041EEF | 0x00421350 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L123) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L7) movies.qb Line 162  |
| ParkEditorCommand | 0x3A085D89 | 0x00465A30 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L730) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L43) edpieces.qb Line 9 park_ed.qb Line 80 tutorials.qb Line 74  |
| ParkEditorGetGapName | 0xA0983C19 | 0x00465AC0 | park_ed.qb Line 191  |
| ParkEditorSetGapName | 0x8EDD1D8B | 0x00465B50 | park_ed.qb Line 197  |
| IsCustomPark | 0x914EAC05 | 0x00465BE0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L299) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L384)  |
| IsUnsavedPark | 0xE17DA7D2 | 0x00465C40 | park_ed.qb Line 160  |
| ObserveNextSkater | 0xB96A2C53 | 0x004213D0 | None |
| PrintMemInfo | 0xAE5057CB | 0x004259F0 | None |
| AnalyzeHeap | 0x18A6ADA4 | 0x004259F0 | None |
| CareerStartLevel | 0xED9644E7 | 0x004205E0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L138) cheats.qb Line 75 skutils.qb Line 192  |
| CareerLevelIs | 0xCBFF3180 | 0x00420720 | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L434) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L33) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L118) comp_scripts.qb Line 28 goal_scripts.qb Line 136 judges.qb Line 36 sk3_pedscripts.qb Line 87  |
| CareerReset | 0x2CEE1330 | 0x004208D0 | None |
| SetGoal | 0x36E006E3 | 0x00420950 | alf_scripts.qb Line 167 cheats.qb Line 272 comp_scripts.qb Line 331 goal_scripts.qb Line 1253  |
| UnSetGoal | 0x32D0F920 | 0x00420A20 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L57)  |
| GetGoal | 0xA571BE3E | 0x00420AB0 | ajc_scripts.qb Line 23 alf_scripts.qb Line 104 bdj_scripts.qb Line 124 cjr_scripts.qb Line 1522 comp_scripts.qb Line 329 cpf_scripts.qb Line 63 goal_scripts.qb Line 170 sk3_pedscripts.qb Line 256  |
| JustGotGoal | 0xB12E13D0 | 0x00420B50 | alf_scripts.qb Line 139 comp_scripts.qb Line 337 goal_scripts.qb Line 1709  |
| SetFlag | 0x1BC80657 | 0x00420BF0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L77) ajc_scripts.qb Line 25 alf_scripts.qb Line 2624 bdj_scripts.qb Line 117 cheats.qb Line 110 cjr_scripts.qb Line 2002 comp_scripts.qb Line 314 cpf_scripts.qb Line 3355 goal_scripts.qb Line 437 js_scripts.qb Line 758 sk3_pedscripts.qb Line 1607 tutorials.qb Line 245  |
| UnSetFlag | 0x1FF8F994 | 0x00420CA0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L66) ajc_scripts.qb Line 33 alf_scripts.qb Line 60 bdj_scripts.qb Line 40 cjr_scripts.qb Line 1992 comp_scripts.qb Line 325 cpf_scripts.qb Line 482 goal_scripts.qb Line 108 tutorials.qb Line 73  |
| GetFlag | 0x8859BE8A | 0x00420D30 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L247) ajc_scripts.qb Line 421 alf_scripts.qb Line 3002 bdj_pedscripts.qb Line 17 bdj_scripts.qb Line 215 cheats.qb Line 297 cjr_scripts.qb Line 1941 comp_scripts.qb Line 524 cpf_scripts.qb Line 334 goal_scripts.qb Line 589 js_scripts.qb Line 763 sk3_pedscripts.qb Line 1493 tutorials.qb Line 212  |
| UnlockNextSecret | 0xE98CFEAB | 0x00420E70 | goal_scripts.qb Line 2781  |
| JustGotFlag | 0x9C061364 | 0x00420DD0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L393) goal_scripts.qb Line 1550  |
| SetScoreGoal | 0x29CB718D | 0x00421630 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L45) goal_scripts.qb Line 346  |
| ClearScoreGoals | 0x88B1E8AA | 0x004215C0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L44) goal_scripts.qb Line 344  |
| SetGlobalFlag | 0xFAEB6309 | 0x00420FA0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L70) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L839) ajc_scripts.qb Line 871 alf_scripts.qb Line 1083 bdj_scripts.qb Line 3597 casmenu.qb Line 208 cheats.qb Line 62 cjr_scripts.qb Line 1569 comp_scripts.qb Line 332 cpf_scripts.qb Line 1306 goal_scripts.qb Line 952 tutorials.qb Line 65  |
| UnSetGlobalFlag | 0x50D198E2 | 0x00421080 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L223) cheats.qb Line 59 goal_scripts.qb Line 2454 jku_scripts.qb Line 693  |
| GetGlobalFlag | 0x8E55AF45 | 0x00421110 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L232) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L371) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L864) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L57) bdj_scripts.qb Line 106 casmenu.qb Line 203 cheats.qb Line 16 goal_scripts.qb Line 2260 jku_scripts.qb Line 611 movies.qb Line 3 tutorials.qb Line 49  |
| ProfileEquals | 0xBAEA8F10 | 0x00421440 | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L11) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L116) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L467) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L64) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L206) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L21) ajc_scripts.qb Line 1313 alf_scripts.qb Line 217 bdj_scripts.qb Line 126 boardselect.qb Line 12 casmenu.qb Line 50 cjr_scripts.qb Line 2647 comp_scripts.qb Line 192 cpf_scripts.qb Line 988 goal_scripts.qb Line 243 grindscripts.qb Line 176 jku_scripts.qb Line 245 sk3_pedscripts.qb Line 900  |
| IsCareerMode | 0x7D873131 | 0x00421540 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L203) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L216) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L65) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L231) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1048) ajc_scripts.qb Line 24 alf_scripts.qb Line 479 bdj_scripts.qb Line 204 cjr_scripts.qb Line 1521 comp_scripts.qb Line 39 cpf_scripts.qb Line 139 goal_scripts.qb Line 119 js_scripts.qb Line 757 sk3_pedscripts.qb Line 565  |
| IsCompetition | 0xF4B4A792 | 0x00420690 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L215) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L161)  |
| EndRun | 0x2B75141F | 0x004216F0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L30)  |
| AllowPause | 0x65225B06 | 0x00421740 | skutils.qb Line 199  |
| EnterObserverMode | 0xA3F2B955 | 0x00421360 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L870)  |
| RefreshServerList | 0xD0BA2864 | 0x004217F0 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L61)  |
| SetJoinMode | 0xEA9BA87A | 0x004219B0 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L32)  |
| LaunchEvent | 0x2CB33744 | 0x00421BC0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L952) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L92) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L508) casmenu.qb Line 318 memcard.qb Line 175 memcardmessages.qb Line 109 park_ed.qb Line 155 promenu.qb Line 5 records.qb Line 125 skutils.qb Line 269 tutorials.qb Line 14  |
| SwitchToMenu | 0xB1F77F99 | 0x00421A40 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L36) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L355) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L142) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L59) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L418) casmenu.qb Line 96 goal_scripts.qb Line 391 memcard.qb Line 108 protricks.qb Line 125 records.qb Line 138 replay.qb Line 26 skutils.qb Line 259 tutorials.qb Line 70  |
| PauseGameFlow | 0x1CA4E279 | 0x00421CC0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L59)  |
| UnpauseGameFlow | 0xB69E1992 | 0x00421D30 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L64) records.qb Line 108  |
| InFrontEnd | 0xC1523F0 | 0x00421DA0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L12) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L134) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L27) casmenu.qb Line 321 memcard.qb Line 501 movies.qb Line 124 sfxmenu.qb Line 17 trickmenu.qb Line 13  |
| InSplitScreenGame | 0x9CB87E60 | 0x00421E10 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L27) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L137) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L592) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L27) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L858) alf_scripts.qb Line 3024 bdj_scripts.qb Line 234 cpf_scripts.qb Line 3294  |
| GameModeEquals | 0x20985922 | 0x00421F40 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L298) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L69) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L48) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1059) bdj_scripts.qb Line 839 park_ed.qb Line 54  |
| OnServer | 0xA330D16C | 0x00421FD0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L181) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L7) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L67) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L78)  |
| ShouldEndRun | 0x3AC453CF | 0x00422040 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L306)  |
| LoadRequestedLevel | 0x61444E64 | 0x004220C0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L22)  |
| TogglePanel | 0x68E3E93A | 0x004221C0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L117) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L209) ajc_scripts.qb Line 1419 goal_scripts.qb Line 2504 tutorials.qb Line 199  |
| InitializeSkaters | 0x2F819A4F | 0x00422250 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L115)  |
| SkatersAreReady | 0xC3E85CEA | 0x00422300 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L41)  |
| RestartLevel | 0x7624A53D | 0x00422400 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L107)  |
| EndRunSelected | 0x267F79D2 | 0x00422470 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L325)  |
| AllSkatersAreIdle | 0xD51E1989 | 0x004224D0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L333)  |
| FirstTrickStarted | 0x2907B087 | 0x00422540 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L315)  |
| FirstTrickCompleted | 0xA63975E4 | 0x004225B0 | None |
| SpawnLevelScript | 0x63671D3B | 0x00422620 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L153)  |
| CalculateFinalScores | 0x89C9A6F2 | 0x00422790 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L357)  |
| ReinsertSkaters | 0x569F81E | 0x00422880 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L34)  |
| UnhookSkaters | 0x37367DC4 | 0x00422960 | None |
| HookUpSkaters | 0x6757A764 | 0x00422A00 | movies.qb Line 161  |
| ShouldRunIntroScript | 0x3F6A4087 | 0x00422AD0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L151)  |
| IntroScriptFinished | 0x69A6E6DC | 0x00422BA0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L156)  |
| LoadSkaters | 0x94464097 | 0x00422C10 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L26)  |
| ToggleScores | 0x832B52CA | 0x00422C80 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L867)  |
| ApplySplitScreenOptions | 0xC15F3AB1 | 0x00422CF0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L146) [gameoptions.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameoptions.q#L22)  |
| ApplyToSkaterProfile | 0x6DDA0FFE | 0x00423B40 | casmenu.qb Line 181  |
| ApplyColorToSkaterProfile | 0x10AA4D8B | 0x00423D90 | casmenu.qb Line 198  |
| RefreshSkaterColors | 0x36279857 | 0x00423F30 | casmenu.qb Line 199  |
| IsTrue | 0x30C0940 | 0x00423FF0 | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1149) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L112) [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L133) [gameoptions.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameoptions.q#L24) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L186) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L52) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L31) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L73) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L81) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L90) casmenu.qb Line 232 memcard.qb Line 246 promenu.qb Line 38  |
| GetCurrentLevel | 0xF08952B6 | 0x00422130 | movies.qb Line 159  |
| StartCompetition | 0x5B718CC8 | 0x00423090 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L163)  |
| EndCompetition | 0x27F67BB8 | 0x00423460 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L87)  |
| CompetitionEnded | 0xFD1BC7B9 | 0x004234D0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L310)  |
| StartCompetitionRun | 0x80BF2C9C | 0x004231B0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L178)  |
| EndCompetitionRun | 0xFC6F2549 | 0x00423220 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L470)  |
| StartHorse | 0xFFF9CD3E | 0x00423540 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L173)  |
| EndHorse | 0xEE822CB8 | 0x004259F0 | None |
| HorseEnded | 0xA1F37E98 | 0x004235B0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L493) horse.qb Line 18  |
| HorseStatusEquals | 0x1081023 | 0x00423620 | horse.qb Line 21  |
| StartHorseRun | 0x3BF7560C | 0x004236A0 | horse.qb Line 119  |
| EndHorseRun | 0x5EFD5B36 | 0x00423710 | horse.qb Line 150  |
| SwitchHorsePlayers | 0xC6B3B44D | 0x00423780 | None |
| UpdateHorseDisplay | 0xF83ED0C9 | 0x004237F0 | None |
| ApplyToHorsePanelString | 0xB01D670C | 0x00423810 | horse.qb Line 82  |
| IsCurrentHorseSkater | 0xB62EC966 | 0x00423940 | horse.qb Line 80  |
| PanelMessagesOnscreen | 0x9EDEF50E | 0x004239D0 | horse.qb Line 40  |
| XTriggered | 0x93C44AF4 | 0x00423A40 | None |
| UsePad | 0xC590C8F7 | 0x00423AB0 | None |
| ReplayTest | 0xD62A4E97 | 0x004259F0 | None |
| CreatePanels | 0xCA3B144B | 0x00424020 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L19) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L380) cheats.qb Line 226  |
| DeletePanel | 0x4576F631 | 0x004240B0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L415) cheats.qb Line 254  |
| InMultiplayerGame | 0x850B3CCA | 0x00421ED0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L208) [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L58) ajc_scripts.qb Line 75 alf_scripts.qb Line 430 bdj_scripts.qb Line 297 cjr_scripts.qb Line 147 cpf_scripts.qb Line 68 goal_scripts.qb Line 331 js_scripts.qb Line 695  |
| ToggleShadowType | 0x1E59F3C7 | 0x00424120 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L19)  |
| IsTopJudge | 0x71B6DD8D | 0x004232B0 | judges.qb Line 25  |
| PlaceIs | 0x4F23C038 | 0x00423340 | alf_scripts.qb Line 3440 judges.qb Line 159  |
| RoundIs | 0x38E02017 | 0x004233D0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L481) comp_scripts.qb Line 148 judges.qb Line 45  |
| CreateMenu | 0xD01A7842 | 0x00424190 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L425) [gamemode.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gamemode.q#L18) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L3) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L598) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L145) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L201) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L166) boardselect.qb Line 108 casmenu.qb Line 90 cheats.qb Line 68 compmenu.qb Line 14 debugmenu.qb Line 50 dialogbox.qb Line 2 memcardmenu.qb Line 3 menu.qb Line 6 movies.qb Line 96 park_ed.qb Line 117 sfxmenu.qb Line 49 skutils.qb Line 240 statsmenu.qb Line 16 trickmenu.qb Line 63  |
| AttachChild | 0xF1E6688E | 0x00424210 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L441) [gamemode.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gamemode.q#L19) [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L10) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L658) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L160) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L223) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L179) casmenu.qb Line 131 cheats.qb Line 69 compmenu.qb Line 21 debugmenu.qb Line 53 dialogbox.qb Line 3 memcardmenu.qb Line 4 movies.qb Line 121 park_ed.qb Line 136 skutils.qb Line 241 statsmenu.qb Line 25  |
| CreateAndAttachMenu | 0xAA74F4FD | 0x00424290 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L422) [gameoptions.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameoptions.q#L81) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L591) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L46) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L147) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L504) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L161) casmenu.qb Line 91 horse.qb Line 71 keyboard.qb Line 22 memcardmenu.qb Line 9 park_ed.qb Line 30 promenu.qb Line 6 records.qb Line 120 replay.qb Line 34 sfxmenu.qb Line 50 trickmenu.qb Line 64 tutorials.qb Line 5  |
| AttachEventHandler | 0xF0F72698 | 0x00424320 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L572) [gameoptions.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameoptions.q#L48) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L578) casmenu.qb Line 262 horse.qb Line 70 keyboard.qb Line 14 promenu.qb Line 3  |
| AttachScript | 0x86E20BC0 | 0x004243A0 | None |
| SetProperty | 0x87E9E4BB | 0x00424420 | frontend.qb Line 58  |
| SetDefaultProperty | 0xEDFA9285 | 0x004244A0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L446) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L144) debugmenu.qb Line 64 menu.qb Line 5 menutest.qb Line 9 park_ed.qb Line 116  |
| DestroyElement | 0xAB938D1E | 0x00424520 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L210) [gameoptions.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameoptions.q#L30) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L425) [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L108) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L227) memcard.qb Line 943 memcardmenu.qb Line 2 movies.qb Line 11 park_ed.qb Line 18 records.qb Line 119 sfxmenu.qb Line 18 skutils.qb Line 239 trickmenu.qb Line 57  |
| DepopulateMenu | 0x3457AF8F | 0x004245B0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L389) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L550) trickmenu.qb Line 94  |
| GameFlow | 0xFB0E23B0 | 0x00424640 | None |
| SetCompetition | 0x52575E3D | 0x004246D0 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L123)  |
| AwardStatPoint | 0x18659121 | 0x00424700 | cheats.qb Line 300 goal_scripts.qb Line 987  |
| ApplyStatChange | 0x6E8747F1 | 0x00424770 | casmenu.qb Line 309  |
| AwardSpecialTrickSlot | 0x8A201DB | 0x004247F0 | goal_scripts.qb Line 2741  |
| UpdateSkaterStats | 0x498442B6 | 0x00424860 | casmenu.qb Line 314  |
| GoalsGreaterThan | 0x219AC99C | 0x0041C760 | goal_scripts.qb Line 2455  |
| GoalsEqualTo | 0xC1AAE5E4 | 0x0041C820 | None |
| MedalsGreaterThan | 0x3CC104F5 | 0x0041C8E0 | goal_scripts.qb Line 2465  |
| MedalsEqualTo | 0x33CEC6F2 | 0x0041C9A0 | None |
| StartServerList | 0x4DC1CE9C | 0x00421860 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L27)  |
| JoinWithPassword | 0x2D2CFCDC | 0x00424910 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L79)  |
| TestNetworkSetup | 0xFD5913E3 | 0x004249A0 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L82)  |
| GetRecordText | 0x8A445094 | 0x004207B0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L394) records.qb Line 146  |
| UpdateRecords | 0x9987C6D4 | 0x00420860 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L380)  |
| SendChatMessage | 0xABE77D21 | 0x00424AE0 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L16) [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L947)  |
| InSlapGame | 0xF3FA8047 | 0x00424B90 | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L113) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L54)  |
| LoadPendingPlayers | 0x895819F7 | 0x00424D00 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L446) [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L14) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L134)  |
| StopServerList | 0xB20324F0 | 0x004218D0 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L31)  |
| FreeServerList | 0xC56129C4 | 0x00421940 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L53)  |
| LaunchQueuedScripts | 0x2B7A2085 | 0x00424D70 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L275)  |
| IsObserving | 0x94DA6B4B | 0x0041FD50 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L276) alf_scripts.qb Line 3079  |
| HideMenu | 0x190BC250 | 0x00424DE0 | [levelmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levelmenu.q#L25)  |
| GetInitialsString | 0x9493CD23 | 0x00424E50 | records.qb Line 123  |
| SetInitialsString | 0xF0CA7391 | 0x00424EF0 | records.qb Line 130  |
| UpdateInitials | 0x91DF5114 | 0x00424F80 | records.qb Line 153  |
| NewRecord | 0x1665CF2F | 0x00425020 | records.qb Line 151  |
| DumpMenuTree | 0xF3678A3E | 0x00425080 | None |
| AttachToSkater | 0x6EF5D484 | 0x00425100 | comp_scripts.qb Line 140 judges.qb Line 248  |
| TryCheatString | 0x8824FF8D | 0x004251A0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L512)  |
| LevelIs | 0x3028488B | 0x00425390 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L543) [settings.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/settings.q#L223)  |
| StartNetworkLobby | 0x11A9BB2E | 0x00425420 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L19)  |
| ObserversAllowed | 0xB0BCD166 | 0x00425490 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L100)  |
| NumPlayersAllowed | 0xF2BF67C0 | 0x00425500 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L136)  |
| AutoDNS | 0x6065FAB | 0x004255D0 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L109)  |
| UsingDefaultMasterServers | 0xCB243D6F | 0x00425680 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L118)  |
| UsingDHCP | 0x6A8A846D | 0x00425730 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L127)  |
| InInternetMode | 0x71CCCB15 | 0x004257E0 | [helper.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/helper.q#L547)  |
| LoadExecPS2 | 0x2F69716C | 0x004259F0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L517)  |
| GameIsOver | 0xF2077387 | 0x00425980 | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1055)  |
| EnteringNetGame | 0x9CD1E601 | 0x00425850 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L65)  |
| DeviceChosen | 0xA2D0F13E | 0x004258D0 | [netmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmenu.q#L91)  |
| TrickOffAllObjects | 0xE4FD1430 | 0x004259F0 | None |
| DumpHeaps | 0x17164733 | 0x004259F0 | None |
| ResetPS2 | 0xD2B7645 | 0x004259F0 | cheats.qb Line 342  |
| ResetHD | 0x47D46626 | 0x004259F0 | cheats.qb Line 345  |
| PAL | 0x6CAD3928 | 0x00404350 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L825) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L22) memcard.qb Line 128  |
| English | 0xD37CFDFF | 0x004259F0 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L458) memcard.qb Line 38 memcardmenu.qb Line 10 memcardmessages.qb Line 25 park_ed.qb Line 127 tutorials.qb Line 344  |
| QuitGame | 0x65B1B819 | 0x00425A00 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L401)  |
| SetPrimaryControllerName | 0x90DC7E67 | 0x00425A50 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L15)  |
| InitializeControllerMenu | 0x58EC2D1C | 0x00425CD0 | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L263)  |
| GameModeChecksumEquals | 0xC7F8CA76 | 0x00425CE0 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L253)  |
| SetTeamMode | 0x8C292C90 | 0x00481A70 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L245)  |
| InTeamGame | 0xF4D79FBE | 0x00425E70 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L964)  |
| ChooseTeam | 0x8CEB7B0C | 0x00481B90 | [game.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/game.q#L971)  |
| InvokeScreen | 0x717F76A1 | 0x004F1920 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L285) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L408)  |
| CloseScreen | 0x80902103 | 0x004F19E0 | None |
| RestripWorld | 0xDAC5C487 | 0x00425ED0 | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L33)  |
| MouseShowCursor | 0x37A5DC79 | 0x00425F20 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L25)  |
| ClipPlaneEnabled | 0x1DE71763 | 0x00425F60 | [levels.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/levels.q#L191) jku_scripts.qb Line 13  |
| DoDeferredStart | 0xE8A32EFA | 0x004EA140 | [gameflow.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gameflow.q#L287)  |
| DoDeferredInternetConnect | 0xEF46DB0A | 0x004DF4A0 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L85)  |
| DeferredLaunchServer | 0xAF40A638 | 0x004DF590 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L87)  |
| GameTypePrefEquals | 0x31D1B008 | 0x00425D70 | None |
| GetVersionNumber | 0x41866721 | 0x00425E10 | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L411)  |
| TestMemberFunction | 0x77484949 | ? | None |
| LoadAnim | 0x89921F5B | ? | [skater_m.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/skater_m.q#L15) bird_a.qb Line 2 crowd_a.qb Line 2 girl_a.qb Line 2 pedestrian_a.qb Line 2 pedfem_a.qb Line 2 skater.qb Line 2 skater_m_bails.qb Line 2 skater_m_basics.qb Line 2 skater_m_flatland.qb Line 2 skater_m_flipgrab.qb Line 2 skater_m_fliptricks.qb Line 2 skater_m_grabtricks.qb Line 2 skater_m_grind.qb Line 2 skater_m_lip.qb Line 2 skater_m_misc.qb Line 2 skater_m_special.qb Line 2 terrorist_a.qb Line 2  |
| MergeSkin | 0x303892A2 | ? | None |
| ApplyMesh | 0x590997D8 | ? | iniskater.qb Line 79  |
| ReplaceSkinTexture | 0x7DC8743D | ? | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L27) cas.qb Line 6 iniskater.qb Line 11 iniskater_f.qb Line 12 iniskater_team.qb Line 106  |
| SetSkaterHSV | 0x9B56CAF9 | ? | iniskater.qb Line 7 iniskater_f.qb Line 6  |
| ResetScale | 0xB9BB6EB8 | ? | scaling.qb Line 2  |
| ApplyScale | 0x34FC0283 | ? | scaling.qb Line 7  |
| SetObjectScale | 0xCB2B1B00 | ? | scaling.qb Line 3  |
| PausePhysics | 0x3522D612 | ? | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L35) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L42) comp_scripts.qb Line 204 cpf_scripts.qb Line 2564  |
| UnPausePhysics | 0x595627C | ? | [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L51) comp_scripts.qb Line 162 cpf_scripts.qb Line 2567  |
| DumpEventBuffer | 0x72C926CA | ? | None |
| SwitchOnShadow | 0x4F50277C | ? | boardselect.qb Line 74  |
| SwitchOffShadow | 0xAC0F36D0 | ? | boardselect.qb Line 25  |
| AnimEquals | 0x1A0F9646 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L898) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L212) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L177) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L390) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L378) grindscripts.qb Line 210 liptricks.qb Line 116  |
| SetException | 0x901FEFCF | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1093) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L104) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L314) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L8) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L17) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L11) grindscripts.qb Line 140 liptricks.qb Line 48 tutorials.qb Line 756  |
| ClearException | 0x66D2E9 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1098) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L83) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L18) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L223) grindscripts.qb Line 4  |
| ClearExceptions | 0x10DA1C88 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L101) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L110) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L312) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L2) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L36) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L93) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L93) comp_scripts.qb Line 187 grindscripts.qb Line 138 liptricks.qb Line 45 tutorials.qb Line 755  |
| ExceptionTriggered | 0x3BB56717 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L982)  |
| GotException | 0x7DAE61C8 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1092)  |
| SetBalanceTrickParams | 0xEA2A9543 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L27)  |
| PlayAnim | 0xB1E7291 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L819) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L122) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L117) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L360) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L20) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L84) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L159) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L26) boardselect.qb Line 29 goal_scripts.qb Line 1959 grindscripts.qb Line 22 liptricks.qb Line 75 skutils.qb Line 96 tutorials.qb Line 764  |
| PlaySecondaryAnim | 0x3428CEF3 | ? | None |
| StopSecondaryAnim | 0xB1A3D393 | ? | None |
| BlendPeriodOut | 0x68C86AEC | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L842) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L114) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L398) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L134) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L9) grindscripts.qb Line 200 liptricks.qb Line 68  |
| LoopingAnim | 0x80FDBDF2 | ? | None |
| AnimFinished | 0x76CC99D5 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L947) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L301) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L630) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L381) skutils.qb Line 72  |
| LeftPressed | 0x78238598 | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L658) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L375)  |
| RightPressed | 0x1D604A9D | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L665) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L414)  |
| Jump | 0x584CF9E9 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1100) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L732) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L337) bdj_scripts.qb Line 3068 girl_a.qb Line 12 pedfem_a.qb Line 12 sk3_pedscripts.qb Line 34  |
| Flipped | 0xC7A712C | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L20) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L123) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L434) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L303) boardselect.qb Line 36 goal_scripts.qb Line 1938  |
| Crouched | 0x4ADC6C2A | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L642) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L376) grindscripts.qb Line 65  |
| OnGround | 0x5EA287F2 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L252) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L899) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L30) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L997) alf_scripts.qb Line 2135 js_scripts.qb Line 588 liptricks.qb Line 181 skutils.qb Line 6 tutorials.qb Line 775  |
| InAir | 0x3527FC07 | ? | [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L3) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L28) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1412) liptricks.qb Line 188 skutils.qb Line 3  |
| OnWall | 0xA32C1A15 | ? | skutils.qb Line 9  |
| OnLip | 0x5CB1FBD8 | ? | skutils.qb Line 12  |
| OnRail | 0xE9851E62 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L134) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L27) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L77) skutils.qb Line 15  |
| InBail | 0x6FC5AAE0 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L95) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L47) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L22) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L38) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1096)  |
| NotInBail | 0xBD4303F4 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L426) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L155) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L3)  |
| IsInBail | 0xA901A50C | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1415) cpf_scripts.qb Line 3669 tutorials.qb Line 544  |
| PlayBonkSound | 0x69E457 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L119) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1246) grindscripts.qb Line 198 liptricks.qb Line 58  |
| PlayCessSound | 0x6F5E9124 | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L107) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L301) tutorials.qb Line 763  |
| PlayLandSound | 0x2C779F22 | ? | None |
| PlayJumpSound | 0xE338369 | ? | None |
| SpeedLessThan | 0xDD468509 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L6) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L908) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L25) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L457) tutorials.qb Line 774  |
| SpeedGreaterThan | 0xE5DF66D7 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L267) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L371) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L537) tutorials.qb Line 762  |
| SpeedEquals | 0x7DCC5FB9 | ? | None |
| Braking | 0x1F8BBD05 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L456)  |
| BrakingOn | 0x80C81FC8 | ? | None |
| BrakingOff | 0xF937CCF8 | ? | None |
| CanKick | 0x2F66333 | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L680) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L470)  |
| CanKickOn | 0x68BF6C13 | ? | None |
| CanKickOff | 0xE8DEB0D7 | ? | None |
| ForceAutokickOn | 0x34DCFC97 | ? | None |
| ForceAutokickOff | 0x257947E | ? | None |
| RestoreAutokick | 0x9FCFDFEB | ? | None |
| AutoKickIsOff | 0x1BAA1D9 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L471)  |
| DoCarPlantBoost | 0x17846595 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1132)  |
| WaitAnim | 0x74CF5C94 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L814) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L135) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L374) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L59) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L539) grindscripts.qb Line 75 liptricks.qb Line 166 tutorials.qb Line 765  |
| FrameIs | 0x922E7D14 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L997) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L206) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L426) grindscripts.qb Line 212 liptricks.qb Line 117  |
| BashOn | 0xD872002D | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L128)  |
| BashOff | 0x290F6010 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L66) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L115)  |
| SetTrickName | 0x4B2EE2BC | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1042) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L394) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L21) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L61) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L163) alf_scripts.qb Line 2131 grindscripts.qb Line 158 liptricks.qb Line 62  |
| SetTrickScore | 0xCB3A8FD2 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1081) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L395) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L22) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L62) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L164) alf_scripts.qb Line 2132 grindscripts.qb Line 157 liptricks.qb Line 63  |
| Display | 0xF32E8D5C | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1044) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L396) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L23) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L81) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L165) alf_scripts.qb Line 2133 grindscripts.qb Line 194 liptricks.qb Line 84  |
| EnableDisplayFlip | 0x721184C7 | ? | liptricks.qb Line 213  |
| DisableDisplayFlip | 0x4AF3B1F7 | ? | None |
| Flip | 0x65011BAA | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L72) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L125) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L438) boardselect.qb Line 37 goal_scripts.qb Line 1939 grindscripts.qb Line 197 liptricks.qb Line 70  |
| Rotate | 0xC876ADF3 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L114) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L96) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L1020) [gspymenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/gspymenu.q#L337) boardselect.qb Line 31 grindscripts.qb Line 15 liptricks.qb Line 212 sk3_pedscripts.qb Line 33  |
| BoardRotate | 0xE0F3A644 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L64) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L182) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L65) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L906) grindscripts.qb Line 199 liptricks.qb Line 1  |
| NoSpin | 0x54EF2B79 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L64)  |
| CanSpin | 0xE2998B9 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L866) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L117)  |
| Move | 0x10C1C887 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L136) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L43) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L212) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L286) boardselect.qb Line 14 grindscripts.qb Line 12 liptricks.qb Line 172  |
| SetSpeed | 0x383B939B | ? | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L7) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L44) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L24) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L83) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L983) comp_scripts.qb Line 195 tutorials.qb Line 806  |
| OrientToNormal | 0x1D1FD4F0 | ? | grindscripts.qb Line 14  |
| Held | 0xEDA2772E | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L498) bdj_scripts.qb Line 1325 cjr_scripts.qb Line 1547 goal_scripts.qb Line 76 judges.qb Line 239 liptricks.qb Line 311 records.qb Line 95 skutils.qb Line 59 tutorials.qb Line 216  |
| Released | 0x4BA9EE9 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L944) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L171) goal_scripts.qb Line 85  |
| HeldLongerThan | 0x2366469C | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L459)  |
| Debounce | 0x240CB86F | ? | bdj_scripts.qb Line 1323 goal_scripts.qb Line 80 records.qb Line 103 tutorials.qb Line 209  |
| DoNextTrick | 0x9D58F25 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L878) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L657) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L177) grindscripts.qb Line 247 liptricks.qb Line 174 skutils.qb Line 80  |
| ClearTricksFrom | 0xCB30572D | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L800) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L781)  |
| SetQueueTricks | 0xD8C79BB0 | ? | [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L111) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L331) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L15) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L108) grindscripts.qb Line 6 liptricks.qb Line 47  |
| ClearTrickQueue | 0x54C33B20 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L421) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L490) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L158) grindscripts.qb Line 70 liptricks.qb Line 46  |
| UseGrindEvents | 0xD4099D35 | ? | liptricks.qb Line 291  |
| DoNextManualTrick | 0x788F9A4E | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L379) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L521) liptricks.qb Line 184 skutils.qb Line 82  |
| SetManualTricks | 0x1FCF080A | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L333) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L16) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L110) grindscripts.qb Line 19  |
| ClearManualTrick | 0x8E3D3BEC | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1073) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L423) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L488) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L159) grindscripts.qb Line 7 liptricks.qb Line 186  |
| SetExtraGrindTricks | 0x6BA35AB4 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L109)  |
| ClearExtraGrindTrick | 0xAB6B8DD9 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L887) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L160) grindscripts.qb Line 162  |
| AirTimeLessThan | 0xC890A84 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L7) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L365) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L878)  |
| AirTimeGreaterThan | 0xBBF2B570 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1097) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L793)  |
| backwards | 0xF8CFD515 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L890) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L3) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L706) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L903) ajc_scripts.qb Line 1144 grindscripts.qb Line 24 jku_scripts.qb Line 359 liptricks.qb Line 158  |
| ClearPanel_Landed | 0x11CA5C42 | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L487) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L89) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L35) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L748) alf_scripts.qb Line 2140 grindscripts.qb Line 76 liptricks.qb Line 183 tutorials.qb Line 754  |
| ClearPanel_Bailed | 0xB8045433 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L103) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L55) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L55) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L47) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L152) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1178) tutorials.qb Line 269  |
| FlipAfter | 0xEBA11B20 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L74) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L178) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L104) grindscripts.qb Line 265 liptricks.qb Line 4  |
| RotateAfter | 0xACAC1BAD | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L64) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L807) liptricks.qb Line 193  |
| BoardRotateAfter | 0x63E93F69 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L843) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L532) grindscripts.qb Line 263 liptricks.qb Line 163  |
| TriggerType | 0x3A717382 | ? | alf_scripts.qb Line 1685 bdj_scripts.qb Line 3232 js_scripts.qb Line 2313  |
| KillSkater | 0x1B572ABF | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L142)  |
| FlipAndRotate | 0xD9DE0C65 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L904) grindscripts.qb Line 279  |
| DoBalanceTrick | 0x7E92670C | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L348) grindscripts.qb Line 186 liptricks.qb Line 73  |
| StopBalanceTrick | 0xE553A5B8 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L337) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L66) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L28) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L78) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L12) liptricks.qb Line 149 tutorials.qb Line 750  |
| SwitchOffBalanceMeter | 0x78E669AB | ? | None |
| SwitchOnBalanceMeter | 0x73727701 | ? | None |
| StartBalanceTrick | 0x6CC475B7 | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L341) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L17)  |
| StateInfoOn | 0xAAC6BE87 | ? | tutorials.qb Line 526  |
| StateInfoOff | 0x1F7E9E58 | ? | None |
| SetState | 0x948EBF96 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L137) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L46) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L25) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L154) boardselect.qb Line 35 comp_scripts.qb Line 178 grindscripts.qb Line 11 liptricks.qb Line 39 tutorials.qb Line 807  |
| SetExceptionThatPreservesBalanceTrick | 0xD9814B93 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L20)  |
| ClearEventBuffer | 0x86928082 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L422) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L489) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L38) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L151) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L258)  |
| DisablePlayerInput | 0x6E24F5FD | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L102) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L112) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L52) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L26) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L130) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1018) comp_scripts.qb Line 190 tutorials.qb Line 42  |
| EnablePlayerInput | 0x56C6C0CD | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L425) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L58) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L113) tutorials.qb Line 797  |
| StartGap | 0x65B9EC39 | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L575) alf_scripts.qb Line 365 bdj_scripts.qb Line 2712 cpf_scripts.qb Line 1549 js_scripts.qb Line 729 skutils.qb Line 180 tutorials.qb Line 568  |
| EndGap | 0xE5399FB2 | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L578) alf_scripts.qb Line 368 bdj_scripts.qb Line 2714 cjr_scripts.qb Line 378 cpf_scripts.qb Line 1551 js_scripts.qb Line 732 tutorials.qb Line 235  |
| StartGapTrick | 0xFC4F2009 | ? | ajc_scripts.qb Line 1314 alf_scripts.qb Line 336 bdj_scripts.qb Line 127 cjr_scripts.qb Line 2648 cpf_scripts.qb Line 3844 tutorials.qb Line 587  |
| CheckGapTricks | 0x42F80E5E | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L638) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L87) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L33) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L746) alf_scripts.qb Line 2138 grindscripts.qb Line 72 liptricks.qb Line 197 tutorials.qb Line 669  |
| ClearGapTricks | 0x196772B | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L100) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L54) [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L88) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L34) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L150) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L747) alf_scripts.qb Line 2139 grindscripts.qb Line 73 liptricks.qb Line 182 tutorials.qb Line 671  |
| GotSpecial | 0x5589B902 | ? | None |
| SetRailSound | 0x947FCCF4 | ? | grindscripts.qb Line 165  |
| SetRollingFriction | 0x510F983B | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L150) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L113) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L344) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L19) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L41) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L116) comp_scripts.qb Line 202 tutorials.qb Line 759  |
| SetSpecialFriction | 0x5E8D9B80 | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L628)  |
| InNollie | 0x1EB61DCE | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L816) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L703) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L566)  |
| NollieOn | 0x41EB710B | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L318) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L648) grindscripts.qb Line 141  |
| NollieOff | 0xFB9B7C9C | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L515) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L247) grindscripts.qb Line 63  |
| EndOfRunDone | 0x4C58771E | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1051) tutorials.qb Line 786  |
| DuplicateTrigger | 0x4562E4A6 | ? | None |
| SparksOn | 0xE62F94A2 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1144) goal_scripts.qb Line 1807 grindscripts.qb Line 134  |
| SparksOff | 0x5436A335 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L98) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L211) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1148) goal_scripts.qb Line 1854 grindscripts.qb Line 136  |
| IsGrind | 0xED888655 | ? | grindscripts.qb Line 133  |
| Vibrate | 0xDF8A5F0A | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L138) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L342) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L18) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L251) alf_scripts.qb Line 2636 cpf_scripts.qb Line 3237 grindscripts.qb Line 64 tutorials.qb Line 751  |
| DoingTrick | 0x58AD903F | ? | [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L107) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L166) alf_scripts.qb Line 2136  |
| BailOn | 0xE0DF1F0A | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L803) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L524)  |
| BailOff | 0x8C3D7864 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L876) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L553) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L114) grindscripts.qb Line 128 liptricks.qb Line 43  |
| BailIsOn | 0xE1D5168 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L244) grindscripts.qb Line 124 liptricks.qb Line 38  |
| RemoveXEvents | 0x70E934D | ? | None |
| YawBetween | 0xB992F3CC | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L857)  |
| PitchGreaterThan | 0xA0551543 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L852)  |
| AbsolutePitchGreaterThan | 0x5E269B2B | ? | [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L42) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L851)  |
| RollGreaterThan | 0xD3313E92 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L867)  |
| YawingLeft | 0xA745C080 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L19)  |
| YawingRight | 0xC8C4D2F4 | ? | None |
| PitchingForward | 0xDAEDA59C | ? | None |
| PitchingBackward | 0x7DD9E92C | ? | None |
| RollingLeft | 0x7328C9AD | ? | None |
| RollingRight | 0x8DCFE388 | ? | None |
| SwitchOffAtomic | 0xE48FD084 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1032) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L528) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L109) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L408) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L13) boardselect.qb Line 17 comp_scripts.qb Line 193 grindscripts.qb Line 178  |
| SwitchOnAtomic | 0x7D0C128 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1021) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L522) [mainmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/mainmenu.q#L130) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L407) grindscripts.qb Line 177  |
| BloodOn | 0x7E1AED6E | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L437)  |
| BloodOff | 0xC67C18D7 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L435)  |
| BloodParticlesOn | 0x9A14DE8F | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L518) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L413) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L61) liptricks.qb Line 135  |
| BloodParticlesOff | 0x1195C40A | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L207)  |
| TweakTrick | 0xBE3E5463 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L496) liptricks.qb Line 115  |
| SetGrindTweak | 0x71B993B7 | ? | grindscripts.qb Line 167  |
| Ledge | 0x315D9ED4 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L40)  |
| BadLedge | 0xBE371B7B | ? | grindscripts.qb Line 303  |
| SkateInAble | 0x55934543 | ? | grindscripts.qb Line 9  |
| ResetSpin | 0xE50D471E | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L974)  |
| LastSpinWas | 0x6C8A1316 | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L615)  |
| LandedFromVert | 0xF37CE040 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L890)  |
| SetLandedFromVert | 0x133E1293 | ? | [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L72) grindscripts.qb Line 10 liptricks.qb Line 194  |
| ResetLandedFromVert | 0xF922431 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L8)  |
| AllowLipNoGrind | 0xC5B4B390 | ? | liptricks.qb Line 272  |
| ClearAllowLipNoGrind | 0xB9EEBFF6 | ? | liptricks.qb Line 204  |
| NoRailTricks | 0xEC681A59 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1353) liptricks.qb Line 175  |
| AllowRailTricks | 0x65A559A | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L7) grindscripts.qb Line 79 liptricks.qb Line 211  |
| SetExtraTricks | 0x7627DC71 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L1125) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L573) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L893) grindscripts.qb Line 20 liptricks.qb Line 112  |
| KillExtraTricks | 0xD5813251 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L802) [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L428) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L313) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L179) grindscripts.qb Line 123 liptricks.qb Line 42  |
| TurnToFaceVelocity | 0x461E5B92 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L97) [optionsmenu.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/optionsmenu.q#L39) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L205)  |
| OnExceptionRun | 0x2C0C9E7B | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L330) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L7) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L549) grindscripts.qb Line 5  |
| SetSkaterCamOverride | 0x3D86E1FE | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1049) comp_scripts.qb Line 203 tutorials.qb Line 785  |
| ClearSkaterCamOverride | 0x360035A4 | ? | [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L16) tutorials.qb Line 244  |
| SetExtraPush | 0xE47FF4B5 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L96)  |
| ShouldMongo | 0x3E8EB713 | ? | [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L126) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L472)  |
| Inside | 0x45010D4B | ? | ajc_scripts.qb Line 1042 alf_scripts.qb Line 544 js_scripts.qb Line 670 sk3_pedscripts.qb Line 1939  |
| SetSlotTrick | 0xB42A1230 | ? | protricks.qb Line 136  |
| ChangeProTricks | 0xABFF7889 | ? | protricks.qb Line 143  |
| TrickOffObject | 0x36B2BE57 | ? | None |
| AdjustBalance | 0x7A0DCD4B | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L366) grindscripts.qb Line 173  |
| SkaterIsNamed | 0x1C5612EE | ? | None |
| AddSkaterToWorld | 0xC09C1B7 | ? | horse.qb Line 77  |
| RemoveSkaterFromWorld | 0xBCE85494 | ? | horse.qb Line 74  |
| Obj_PrintDetails | 0xC2404947 | ? | None |
| Obj_ModelEquals | 0xCE6F36C1 | ? | None |
| Obj_Flip | 0x27A98022 | ? | None |
| Obj_PlayStream | 0xDB05A233 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L48) ajc_scripts.qb Line 308 alf_scripts.qb Line 812 bdj_pedscripts.qb Line 52 bdj_scripts.qb Line 2291 cjr_scripts.qb Line 747 cpf_scripts.qb Line 548 jku_scripts.qb Line 355 sk3_pedscripts.qb Line 219  |
| Obj_StopStream | 0xA738AEB8 | ? | ajc_scripts.qb Line 402 alf_scripts.qb Line 756 cjr_scripts.qb Line 1051 sk3_pedscripts.qb Line 1282  |
| Obj_AttachFrame | 0xDBBF069E | ? | [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L410) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L10) liptricks.qb Line 141  |
| FollowWaypointPath | 0x787C58E4 | ? | None |
| LookAtNode | 0xBFCF3AA3 | ? | None |
| Obj_WaitForStreamAvailable | 0xE46DB283 | ? | None |
| Obj_WaitForStreamToStart | 0x4F6BFC7B | ? | None |
| Obj_WaitStreamFinished | 0xCA7E7942 | ? | None |
| Obj_ShadowOn | 0xF272C43A | ? | None |
| Obj_ShadowOff | 0xAAF6E513 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L213) alf_scripts.qb Line 1571  |
| RunAnim | 0x22660F9A | ? | None |
| CycleAnim | 0x1D5206A8 | ? | None |
| Obj_WaitRotate | 0xBDC4C878 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L135) ajc_scripts.qb Line 483 alf_scripts.qb Line 672 bdj_pedscripts.qb Line 150 bdj_scripts.qb Line 2242 cjr_scripts.qb Line 209 cpf_scripts.qb Line 566 js_scripts.qb Line 825 object.qb Line 65 sk3_pedscripts.qb Line 135  |
| Obj_WaitAnimFinished | 0xB628A959 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L234) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L504) ajc_scripts.qb Line 303 alf_scripts.qb Line 773 bdj_pedscripts.qb Line 109 bdj_scripts.qb Line 1626 cjr_scripts.qb Line 751 cpf_scripts.qb Line 492 jku_scripts.qb Line 108 object.qb Line 31 sk3_pedscripts.qb Line 137  |
| Obj_WaitMove | 0xDBFDD02F | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L195) ajc_scripts.qb Line 283 alf_scripts.qb Line 1387 bdj_scripts.qb Line 1615 cjr_scripts.qb Line 207 cpf_scripts.qb Line 573 goal_scripts.qb Line 742 jku_scripts.qb Line 363 object.qb Line 68 sk3_pedscripts.qb Line 1241  |
| Obj_StopMoving | 0x68E1F022 | ? | None |
| Obj_StopRotating | 0xDFBE3DB3 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L224) bdj_scripts.qb Line 1727  |
| Obj_StopMovingAndRotating | 0x939DF7C7 | ? | object.qb Line 61 sk3_pedscripts.qb Line 848  |
| Obj_PlaySound | 0xAFA20E18 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L33) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L261) ajc_scripts.qb Line 229 alf_scripts.qb Line 716 bdj_pedscripts.qb Line 103 bdj_scripts.qb Line 578 cjr_scripts.qb Line 149 cpf_scripts.qb Line 693 js_scripts.qb Line 248 sk3_pedscripts.qb Line 478  |
| Obj_AdjustSound | 0x3E5E8023 | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L340) bdj_scripts.qb Line 2174 cpf_scripts.qb Line 2407  |
| Obj_StopSound | 0x4E4132D6 | ? | ajc_scripts.qb Line 228 alf_scripts.qb Line 1436 bdj_scripts.qb Line 2119 cjr_scripts.qb Line 1632 sk3_pedscripts.qb Line 1562  |
| Obj_SetSound | 0xE8347171 | ? | None |
| Obj_Rotate | 0x5CF1B7D4 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L134) ajc_scripts.qb Line 1206 bdj_scripts.qb Line 1665 cpf_scripts.qb Line 2142  |
| Obj_RotX | 0xB231A9D | ? | ajc_scripts.qb Line 1516 alf_scripts.qb Line 2034 bdj_scripts.qb Line 2474 cjr_scripts.qb Line 208 cpf_scripts.qb Line 2539 goal_scripts.qb Line 922 js_scripts.qb Line 1086  |
| Obj_RotY | 0x7C242A0B | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L192) ajc_scripts.qb Line 1210 alf_scripts.qb Line 525 bdj_scripts.qb Line 1643 cjr_scripts.qb Line 2547 cpf_scripts.qb Line 2794 goal_scripts.qb Line 737 js_scripts.qb Line 824  |
| Obj_RotZ | 0xE52D7BB1 | ? | alf_scripts.qb Line 2036 bdj_scripts.qb Line 2158 cjr_scripts.qb Line 2629 cpf_scripts.qb Line 2538 goal_scripts.qb Line 923  |
| Obj_StorePos | 0x8E52ABEA | ? | object.qb Line 53 sk3_pedscripts.qb Line 840  |
| Obj_StoreNode | 0xC8CC6820 | ? | object.qb Line 54 sk3_pedscripts.qb Line 841  |
| Obj_LookAtNodeStored | 0xA5A2D218 | ? | sk3_pedscripts.qb Line 1254  |
| Obj_LookAtNodeLinked | 0x6419CEFF | ? | ajc_scripts.qb Line 1065 alf_scripts.qb Line 778 bdj_pedscripts.qb Line 156 cpf_scripts.qb Line 1098 sk3_pedscripts.qb Line 133  |
| Obj_LookAtPosStored | 0xE8D121CB | ? | object.qb Line 64 sk3_pedscripts.qb Line 1232  |
| Obj_MoveToPosStored | 0x8B669799 | ? | object.qb Line 66 sk3_pedscripts.qb Line 1238  |
| Obj_RandomPathMode | 0x434EA1FB | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L498) jku_scripts.qb Line 101  |
| Obj_FollowPathStored | 0xCC19C48A | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L513)  |
| Obj_LookAtNode | 0x103BD253 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L90) ajc_scripts.qb Line 420 alf_scripts.qb Line 1098 cjr_scripts.qb Line 793 cpf_scripts.qb Line 564 jku_scripts.qb Line 358  |
| Obj_LookAtPos | 0x74C30242 | ? | None |
| Obj_LookAtRelPos | 0x33DF698F | ? | cpf_scripts.qb Line 3086  |
| Obj_LookAtObject | 0x33E04032 | ? | ajc_scripts.qb Line 456 alf_scripts.qb Line 1012 bdj_pedscripts.qb Line 148 cjr_scripts.qb Line 1129 cpf_scripts.qb Line 708 jku_scripts.qb Line 832 js_scripts.qb Line 551 sk3_pedscripts.qb Line 361  |
| Obj_MoveToLink | 0x3BCAAC3F | ? | alf_scripts.qb Line 2822 bdj_scripts.qb Line 2875 cpf_scripts.qb Line 2577  |
| Obj_MoveToNode | 0x8819DD8B | ? | [buttonscripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/buttonscripts.q#L24) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L82) ajc_scripts.qb Line 896 alf_scripts.qb Line 1091 bdj_scripts.qb Line 1621 boardselect.qb Line 28 cjr_scripts.qb Line 206 comp_scripts.qb Line 141 cpf_scripts.qb Line 619 goal_scripts.qb Line 1958 jku_scripts.qb Line 360 tutorials.qb Line 251  |
| Obj_MoveToPos | 0x84EC6600 | ? | None |
| Obj_MoveToRelPos | 0xEA81A32B | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L194) ajc_scripts.qb Line 1107 alf_scripts.qb Line 705 bdj_scripts.qb Line 1396 cpf_scripts.qb Line 2668 goal_scripts.qb Line 741 sk3_pedscripts.qb Line 1774  |
| Obj_IsMoving | 0x21ACCF0D | ? | ajc_scripts.qb Line 672 alf_scripts.qb Line 882  |
| Obj_IsRotating | 0x7BC461AE | ? | None |
| Obj_SetConstantHeight | 0xAA3CB476 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L59) alf_scripts.qb Line 1381 bdj_scripts.qb Line 1855 cpf_scripts.qb Line 536 sk3_pedscripts.qb Line 127  |
| Obj_FollowPath | 0xBFB0031D | ? | ajc_scripts.qb Line 281 alf_scripts.qb Line 1100 bdj_scripts.qb Line 2495 cjr_scripts.qb Line 684 cpf_scripts.qb Line 572 sk3_pedscripts.qb Line 148  |
| Obj_FollowPathLinked | 0xDA2D86D | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L35) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L253) ajc_scripts.qb Line 630 alf_scripts.qb Line 880 bdj_scripts.qb Line 1642 cjr_scripts.qb Line 1076 cpf_scripts.qb Line 1144 jku_scripts.qb Line 93 js_scripts.qb Line 247 sk3_pedscripts.qb Line 150  |
| Obj_SetPathVelocity | 0xFB603EA9 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L24) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L248) ajc_scripts.qb Line 225 alf_scripts.qb Line 879 bdj_pedscripts.qb Line 8 bdj_scripts.qb Line 1632 cjr_scripts.qb Line 679 cpf_scripts.qb Line 489 jku_scripts.qb Line 92 js_scripts.qb Line 245 sk3_pedscripts.qb Line 130  |
| Obj_SetPathAcceleration | 0xD6697AD0 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L23) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L254) ajc_scripts.qb Line 280 alf_scripts.qb Line 1711 bdj_scripts.qb Line 1633 cjr_scripts.qb Line 680 cpf_scripts.qb Line 487 jku_scripts.qb Line 94 js_scripts.qb Line 246  |
| Obj_SetPathDeceleration | 0xA67FC783 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L27) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L255) alf_scripts.qb Line 1712 bdj_scripts.qb Line 1721 cjr_scripts.qb Line 681 cpf_scripts.qb Line 488 jku_scripts.qb Line 95  |
| Obj_SetPathMinStopVel | 0x2CA63CDF | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L28) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L256) alf_scripts.qb Line 1710 jku_scripts.qb Line 96  |
| Obj_StopAlongPath | 0xFE71453F | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L38) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L277) ajc_scripts.qb Line 527 alf_scripts.qb Line 907 bdj_pedscripts.qb Line 106 bdj_scripts.qb Line 2952 cjr_scripts.qb Line 1294 cpf_scripts.qb Line 490 jku_scripts.qb Line 111 sk3_pedscripts.qb Line 200  |
| Obj_StartAlongPath | 0xBD6C6807 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L45) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L284) ajc_scripts.qb Line 1071 alf_scripts.qb Line 926 cpf_scripts.qb Line 496 jku_scripts.qb Line 119 sk3_pedscripts.qb Line 308  |
| Obj_SetPathTurnDist | 0x76003D82 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L25) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L252) ajc_scripts.qb Line 278 alf_scripts.qb Line 877 bdj_pedscripts.qb Line 5 bdj_scripts.qb Line 2168 cpf_scripts.qb Line 533 js_scripts.qb Line 243 sk3_pedscripts.qb Line 124  |
| Obj_SetGroundOffset | 0xBF9FFFE5 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L22) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L246) ajc_scripts.qb Line 275 alf_scripts.qb Line 875 bdj_pedscripts.qb Line 3 cpf_scripts.qb Line 531 jku_scripts.qb Line 91 js_scripts.qb Line 241 sk3_pedscripts.qb Line 122  |
| Obj_PlayAnim | 0x2CB9AD09 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L279) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L505) ajc_scripts.qb Line 302 alf_scripts.qb Line 704 bdj_pedscripts.qb Line 108 bdj_scripts.qb Line 1622 cjr_scripts.qb Line 60 comp_scripts.qb Line 167 cpf_scripts.qb Line 491 jku_scripts.qb Line 99 js_scripts.qb Line 482 object.qb Line 30 sk3_pedscripts.qb Line 134  |
| Obj_SetAnimCycleMode | 0x58C52F64 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L233) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L503) ajc_scripts.qb Line 1253 alf_scripts.qb Line 1204 bdj_pedscripts.qb Line 151 bdj_scripts.qb Line 2971 cpf_scripts.qb Line 567 jku_scripts.qb Line 107 sk3_pedscripts.qb Line 136  |
| Obj_AnimEquals | 0xB5FB7EB6 | ? | alf_scripts.qb Line 804  |
| Obj_StickToGround | 0xC5ECA638 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L21) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L245) ajc_scripts.qb Line 276 alf_scripts.qb Line 876 bdj_pedscripts.qb Line 4 bdj_scripts.qb Line 1634 cjr_scripts.qb Line 682 cpf_scripts.qb Line 532 jku_scripts.qb Line 90 js_scripts.qb Line 242 sk3_pedscripts.qb Line 123  |
| Obj_PathHeading | 0xD8F4BC32 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L60) ajc_scripts.qb Line 279 alf_scripts.qb Line 878 bdj_pedscripts.qb Line 7 bdj_scripts.qb Line 1635 cjr_scripts.qb Line 683 cpf_scripts.qb Line 534 jku_scripts.qb Line 795 js_scripts.qb Line 244 sk3_pedscripts.qb Line 129  |
| Obj_AnimComplete | 0x2889C6C9 | ? | ajc_scripts.qb Line 530  |
| Obj_SetException | 0x2A72CBCC | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L36) ajc_scripts.qb Line 301 alf_scripts.qb Line 712 bdj_pedscripts.qb Line 14 bdj_scripts.qb Line 2756 cjr_scripts.qb Line 39 cpf_scripts.qb Line 537 goal_scripts.qb Line 739 js_scripts.qb Line 447 sk3_pedscripts.qb Line 169 tutorials.qb Line 725  |
| Obj_ClearException | 0x1748DF96 | ? | sk3_pedscripts.qb Line 1560  |
| Obj_ClearExceptions | 0xD0775E28 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L217) ajc_scripts.qb Line 299 alf_scripts.qb Line 710 bdj_pedscripts.qb Line 12 bdj_scripts.qb Line 2754 cjr_scripts.qb Line 37 cpf_scripts.qb Line 486 goal_scripts.qb Line 760 js_scripts.qb Line 445 sk3_pedscripts.qb Line 165 tutorials.qb Line 731  |
| Obj_ExceptionTriggered | 0x88E5C865 | ? | None |
| Obj_GotException | 0xC7C345CB | ? | None |
| Obj_EnableExceptions | 0x9159DEA8 | ? | None |
| Obj_DisableExceptions | 0x4B6D7858 | ? | None |
| Die | 0xC6870028 | ? | ajc_scripts.qb Line 394 alf_scripts.qb Line 450 bdj_pedscripts.qb Line 188 bdj_scripts.qb Line 1616 cjr_scripts.qb Line 211 cpf_scripts.qb Line 907 goal_scripts.qb Line 735 jku_scripts.qb Line 80 js_scripts.qb Line 232 sk3_pedscripts.qb Line 1919  |
| Obj_SetInnerRadius | 0x82A0A873 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L218) ajc_scripts.qb Line 300 alf_scripts.qb Line 735 bdj_pedscripts.qb Line 13 bdj_scripts.qb Line 2771 cjr_scripts.qb Line 55 cpf_scripts.qb Line 538 goal_scripts.qb Line 738 js_scripts.qb Line 446 sk3_pedscripts.qb Line 167  |
| Obj_SetOuterRadius | 0x8CB5D0C0 | ? | ajc_scripts.qb Line 487 alf_scripts.qb Line 711 bdj_pedscripts.qb Line 37 bdj_scripts.qb Line 2755 cjr_scripts.qb Line 38 cpf_scripts.qb Line 699 js_scripts.qb Line 454 sk3_pedscripts.qb Line 168  |
| Obj_FlagSet | 0x4BABC987 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L86) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L364) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L65) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L296) ajc_scripts.qb Line 344 alf_scripts.qb Line 489 bdj_scripts.qb Line 1380 cpf_scripts.qb Line 393 goal_scripts.qb Line 953 jku_scripts.qb Line 246 js_scripts.qb Line 1098 liptricks.qb Line 67 sk3_pedscripts.qb Line 126 skutils.qb Line 100  |
| Obj_FlagNotSet | 0x53EBEE03 | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L36) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1166) ajc_scripts.qb Line 290 bdj_scripts.qb Line 3010 jku_scripts.qb Line 249 js_scripts.qb Line 576 sk3_pedscripts.qb Line 132  |
| Obj_SetFlag | 0xBE563426 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L808) [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L29) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L369) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L6) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L37) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1167) ajc_scripts.qb Line 268 alf_scripts.qb Line 3473 bdj_scripts.qb Line 1368 cpf_scripts.qb Line 718 goal_scripts.qb Line 908 jku_scripts.qb Line 230 js_scripts.qb Line 577 liptricks.qb Line 106 sk3_pedscripts.qb Line 42  |
| Obj_ClearFlag | 0x6C2B67F9 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L87) [groundtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/groundtricks.q#L372) [looptricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/looptricks.q#L26) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L156) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L37) ajc_scripts.qb Line 271 alf_scripts.qb Line 2115 bdj_scripts.qb Line 1372 cpf_scripts.qb Line 879 grindscripts.qb Line 129 jku_scripts.qb Line 231 liptricks.qb Line 205 sk3_pedscripts.qb Line 75  |
| Obj_SpawnScript | 0x23A4E5C2 | ? | [bails.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/bails.q#L132) [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L74) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L257) [tricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/tricks.q#L1108) ajc_scripts.qb Line 321 alf_scripts.qb Line 1084 bdj_scripts.qb Line 1422 cpf_scripts.qb Line 2836 jku_scripts.qb Line 450 object.qb Line 63  |
| Obj_KillSpawnedScript | 0xFBD89CD5 | ? | ajc_scripts.qb Line 1267 bdj_scripts.qb Line 1421 jku_scripts.qb Line 799 object.qb Line 37  |
| Obj_SwitchScript | 0x714937C7 | ? | ajc_scripts.qb Line 422 cjr_scripts.qb Line 1291 cpf_scripts.qb Line 524 object.qb Line 44 sk3_pedscripts.qb Line 201  |
| Obj_Visible | 0x20D125D7 | ? | ajc_scripts.qb Line 1518  |
| Obj_Invisible | 0x3578E5A9 | ? | ajc_scripts.qb Line 1515  |
| Obj_ObjectInRadius | 0x67660FE5 | ? | ajc_scripts.qb Line 307 alf_scripts.qb Line 527 bdj_scripts.qb Line 2989 cpf_scripts.qb Line 500 jku_scripts.qb Line 801 js_scripts.qb Line 558 object.qb Line 21 sk3_pedscripts.qb Line 1496  |
| Obj_ObjectNotInRadius | 0xA3EB78E4 | ? | alf_scripts.qb Line 534 jku_scripts.qb Line 812 js_scripts.qb Line 557  |
| Obj_ObjectInRect | 0x6520B902 | ? | [framework.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/framework.q#L120) [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L275) cpf_scripts.qb Line 1965 jku_scripts.qb Line 845  |
| Obj_ObjectNotInRect | 0x3B6B66C3 | ? | [sk3_scripts.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/sk3_scripts.q#L397)  |
| Obj_VarSet | 0x7BF06083 | ? | ajc_scripts.qb Line 561 alf_scripts.qb Line 1033 bdj_scripts.qb Line 3011 cpf_scripts.qb Line 1779 goal_scripts.qb Line 951 sk3_pedscripts.qb Line 288  |
| Obj_VarPrintf | 0x60DF14D2 | ? | None |
| Obj_VarPrint | 0x6F9A07F9 | ? | None |
| Obj_VarInc | 0xA661A29 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L788) ajc_scripts.qb Line 576 alf_scripts.qb Line 1036 bdj_scripts.qb Line 3021 cjr_scripts.qb Line 2402 cpf_scripts.qb Line 1785 goal_scripts.qb Line 969 sk3_pedscripts.qb Line 984  |
| Obj_VarDec | 0xE14A50B1 | ? | None |
| Obj_VarAdd | 0x60FE36B8 | ? | None |
| Obj_VarSub | 0xC5E6C783 | ? | None |
| Obj_VarNeg | 0xEBB0117E | ? | None |
| Obj_VarLE | 0x8C112320 | ? | None |
| Obj_VarLT | 0xE6A103D2 | ? | None |
| Obj_VarGE | 0x6FE5FAEB | ? | sk3_pedscripts.qb Line 1108  |
| Obj_VarGT | 0x555DA19 | ? | alf_scripts.qb Line 1037  |
| Obj_VarEQ | 0x47094C14 | ? | [airtricks.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/airtricks.q#L789) ajc_scripts.qb Line 567 alf_scripts.qb Line 1031 bdj_scripts.qb Line 3023 cjr_scripts.qb Line 2403 cpf_scripts.qb Line 1786 goal_scripts.qb Line 1016  |
| Obj_VarNE | 0xBE2741A2 | ? | None |
| Obj_VarAND | 0x9A11DE32 | ? | None |
| Obj_ApplyScaling | 0x657FF1ED | ? | ajc_scripts.qb Line 292 alf_scripts.qb Line 1007 bdj_scripts.qb Line 1576 cjr_scripts.qb Line 1715 cpf_scripts.qb Line 1208 jku_scripts.qb Line 714 sk3_pedscripts.qb Line 1060  |
| Obj_EnableScaling | 0x347FF11B | ? | ajc_scripts.qb Line 294  |
| Obj_DisableScaling | 0xF951AA64 | ? | None |
| Obj_SetColor | 0x76ECFA1C | ? | alf_scripts.qb Line 2291  |
| Ped_AvoidSkater | 0xEA96755A | ? | object.qb Line 58 sk3_pedscripts.qb Line 985  |
| BouncyObj_PlayerCollisionOn | 0xF9055D81 | ? | None |
| BouncyObj_PlayerCollisionOff | 0xF64EF88E | ? | None |
| BouncyObj_Go | 0xFEA0E952 | ? | bdj_scripts.qb Line 1831  |
| MoveToRandomRestart | 0xBF450BAB | ? | [netmessages.q](https://github.com/Vadru93/LevelMod/blob/master/LevelMod/Data/Scripts/LevelMod/netmessages.q#L56)  |
