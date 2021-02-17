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
| OnReload | ? | ? | ? | ? |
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
| ForEachIn | ? | ? | ? | ? |
| UpdateWheelColor | ? | ? | ? | ? |
| ApplyChangeGamma | ? | ? | ? | ? |
| MoveMenu | ? | ? | ? | ? |
| AttemptMenuSelect | ? | ? | ? | ? |
| MakeMenuZoomOn | ? | ? | ? | ? |
| MakeMenuPopOffScreen | ? | ? | ? | ? |
| DisplayCorrectDeckSet | ? | ? | ? | ? |
| UpdateCareerInfoMenu | ? | ? | ? | ? |
| UpdateSliderInfoMenu | ? | ? | ? | ? |
| GotParam | ? | ? | ? | ? |
| LaunchCommand | ? | ? | ? | ? |
| JumpToScript | ? | ? | ? | ? |
| GotoPreserveParams | ? | ? | ? | ? |
| GotoRandomScript | ? | ? | ? | ? |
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
| PlaySound | ? | ? | ? | ? |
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
| AddMusicTrack | ? | ? | ? | ? |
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
| ReplaceSkinTexture | ? | ? | ? | ? |
| SetObjectScale | ? | ? | ? | ? |
| SwitchOnShadow | ? | ? | ? | ? |
| ClearException | ? | ? | ? | ? |
| SetBalanceTrickParams | ? | ? | ? | ? |
| BlendPeriodOut | ? | ? | ? | ? |
| RightPressed | ? | ? | ? | ? |
| OnGround | ? | ? | ? | ? |
| OnRail | ? | ? | ? | ? |
| PlayBonkSound | ? | ? | ? | ? |
| SpeedLessThan | ? | ? | ? | ? |
| BrakingOn | ? | ? | ? | ? |
| CanKickOff | ? | ? | ? | ? |
| AutoKickIsOff | ? | ? | ? | ? |
| BashOn | ? | ? | ? | ? |
| Display | ? | ? | ? | ? |
| Rotate | ? | ? | ? | ? |
| Move | ? | ? | ? | ? |
| Released | ? | ? | ? | ? |
| ClearTricksFrom | ? | ? | ? | ? |
| DoNextManualTrick | ? | ? | ? | ? |
| ClearExtraGrindTrick | ? | ? | ? | ? |
| ClearPanel_Landed | ? | ? | ? | ? |
| BoardRotateAfter | ? | ? | ? | ? |
| DoBalanceTrick | ? | ? | ? | ? |
| StartBalanceTrick | ? | ? | ? | ? |
| SetExceptionThatPreservesBalanceTrick | ? | ? | ? | ? |
| StartGap | ? | ? | ? | ? |
| ClearGapTricks | ? | ? | ? | ? |
| SetSpecialFriction | ? | ? | ? | ? |
| EndOfRunDone | ? | ? | ? | ? |
| IsGrind | ? | ? | ? | ? |
| BailOff | ? | ? | ? | ? |
| PitchGreaterThan | ? | ? | ? | ? |
| YawingRight | ? | ? | ? | ? |
| RollingRight | ? | ? | ? | ? |
| BloodOff | ? | ? | ? | ? |
| SetGrindTweak | ? | ? | ? | ? |
| ResetSpin | ? | ? | ? | ? |
| ResetLandedFromVert | ? | ? | ? | ? |
| AllowRailTricks | ? | ? | ? | ? |
| OnExceptionRun | ? | ? | ? | ? |
| ShouldMongo | ? | ? | ? | ? |
| TrickOffObject | ? | ? | ? | ? |
| RemoveSkaterFromWorld | ? | ? | ? | ? |
| Obj_PlayStream | ? | ? | ? | ? |
| LookAtNode | ? | ? | ? | ? |
| Obj_ShadowOn | ? | ? | ? | ? |
| Obj_WaitRotate | ? | ? | ? | ? |
| Obj_StopRotating | ? | ? | ? | ? |
| Obj_StopSound | ? | ? | ? | ? |
| Obj_RotY | ? | ? | ? | ? |
| Obj_LookAtNodeStored | ? | ? | ? | ? |
| Obj_RandomPathMode | ? | ? | ? | ? |
| Obj_LookAtRelPos | ? | ? | ? | ? |
| Obj_MoveToPos | ? | ? | ? | ? |
| Obj_SetConstantHeight | ? | ? | ? | ? |
| Obj_SetPathAcceleration | ? | ? | ? | ? |
| Obj_StartAlongPath | ? | ? | ? | ? |
| Obj_SetAnimCycleMode | ? | ? | ? | ? |
| Obj_AnimComplete | ? | ? | ? | ? |
| Obj_ExceptionTriggered | ? | ? | ? | ? |
| Die | ? | ? | ? | ? |
| Obj_FlagNotSet | ? | ? | ? | ? |
| Obj_KillSpawnedScript | ? | ? | ? | ? |
| Obj_ObjectInRadius | ? | ? | ? | ? |
| Obj_VarSet | ? | ? | ? | ? |
| Obj_VarDec | ? | ? | ? | ? |
| Obj_VarLE | ? | ? | ? | ? |
| Obj_VarEQ | ? | ? | ? | ? |
| Obj_EnableScaling | ? | ? | ? | ? |
| BouncyObj_PlayerCollisionOn | ? | ? | ? | ? |
# More Info
| Name | Checksum | Address | References |
| :- | :- | :- | :- |
| Wait | 0x82117C1A | 0x00413830 | ? |
| PrintStruct | 0xBE304E86 | 0x00418180 | ? |
| Printf | 0x2DE8C60E | 0x00418190 | ? |
| SetHackFlag | 0xD7C4D47D | 0x00418200 | ? |
| HackFlagIsSet | 0x934D4C7E | 0x00418230 | ? |
| SetCurrentSkaterProfile | 0xBF7CDB84 | 0x00418240 | ? |
| CurrentSkaterProfileIs | 0x22EA2FB0 | 0x004182D0 | ? |
| AddSkaterProfile | 0xDE21B2F | 0x00418360 | ? |
| SyncPlayer2Profile | 0x8E7EFE67 | 0x004183E0 | ? |
| EnableSkaterRotation | 0x6C32450F | 0x00418450 | ? |
| DisableSkaterRotation | 0xA46CE145 | 0x004184A0 | ? |
| ResetSkaterRotation | 0xF557D3C3 | 0x004184F0 | ? |
| SetSkaterRotationPad | 0x22BB1A34 | 0x00418560 | ? |
| LoadLevelGeometry | 0x4634C9D2 | 0x00418690 | ? |
| LoadNodeArray | 0xAAD6C3C7 | 0x00419C60 | ? |
| ReLoadNodeArray | 0xD4D50CDB | 0x00419D50 | ? |
| ParseNodeArray | 0x52B5D59F | 0x00419870 | ? |
| SetRenderModeCPU | 0x19AE22B8 | 0x00419D70 | ? |
| SetRenderModeVU | 0x85CBDB78 | 0x00419DE0 | ? |
| SetBackgroundColor | 0x22241BA0 | 0x00419E50 | ? |
| SetBSPAmbientColor | 0x8F745242 | 0x00419F20 | ? |
| SetDFFAmbientColor | 0x5B7DADB6 | 0x0041A010 | ? |
| SetDFFDirectColor | 0x33369165 | 0x0041A100 | ? |
| SetDFFDirectRotation | 0x235ABC5C | 0x00431200 | ? |
| SetDFFDirectActive | 0x7D47BC5D | 0x00431340 | ? |
| SetDynamicLightModulationFactor | 0x71C7B74B | 0x0041A210 | ? |
| SetClippingDistances | 0x3E8AE7E7 | 0x0041A2E0 | ? |
| SetTrivialFarZClip | 0x1F64C5F0 | 0x0041A400 | ? |
| SetWorldSize | 0x2A214DDF | 0x0041B890 | ? |
| SetMovementVelocity | 0xE3CB715C | 0x0041B920 | ? |
| SetRotateVelocity | 0x683E17D2 | 0x0041B9B0 | ? |
| SkaterLastScoreLandedGreaterThan | 0xD4EFB7A0 | 0x0041C540 | ? |
| SkaterLastScoreLandedLessThan | 0x2F030DD | 0x0041C630 | ? |
| SkaterTotalScoreGreaterThan | 0xF6C80F5A | 0x0041C660 | ? |
| SkaterTotalScoreLessThan | 0xF2FB29E3 | 0x0041C6A0 | ? |
| SkaterCurrentScorePotGreaterThan | 0xE565465B | 0x0041C6E0 | ? |
| SkaterCurrentScorePotLessThan | 0x68D03599 | 0x0041C720 | ? |
| SkaterSpeedGreaterThan | 0x26AAB957 | 0x0041C380 | ? |
| SkaterSpeedLessThan | 0x4C127916 | 0x0041C460 | ? |
| ToggleAlwaysSpecial | 0x8546AC84 | 0x0041C2B0 | ? |
| OnReload | 0x5BE5CACF | 0x004259F0 | ? |
| ResetEngine | 0x159074CC | 0x0041BA40 | ? |
| ResetSkaters | 0x2BED17BB | 0x0041BAB0 | ? |
| SetVideoMode | 0xCFEEFAF7 | 0x0041BE70 | ? |
| ToggleMetrics | 0x76E6952 | 0x0041BB20 | ? |
| ToggleVRAMViewer | 0xF952B12C | 0x0041BC00 | ? |
| ToggleLightViewer | 0x64199F06 | 0x0041BE00 | ? |
| DumpVRAMUsage | 0xD8F7FFC | 0x0041BC60 | ? |
| SetVRAMPackContext | 0x2A704C3E | 0x0041D3F0 | ? |
| ToggleImageViewer | 0x77366F62 | 0x0041BCD0 | ? |
| ToggleSkater | 0x200E221C | 0x0041BFA0 | ? |
| ReloadCurrentSkater | 0x9079E9A9 | 0x0041C040 | ? |
| ViewSkaterModel | 0xCE1908AD | 0x0041C0C0 | ? |
| RemoveAllSkaters | 0xA4F8F1E5 | 0x0041C130 | ? |
| Cleanup | 0x35B7CB26 | 0x0041D120 | ? |
| debugrendermode | 0x70CCD956 | 0x004259F0 | ? |
| debugtoggletextureupload | 0x343A1E85 | 0x004259F0 | ? |
| debugtoggletexturedraw | 0x54CD2618 | 0x004259F0 | ? |
| debugtogglepointdraw | 0xEE07B8F6 | 0x004259F0 | ? |
| debugrendertest1 | 0x9B5BBB50 | 0x004259F0 | ? |
| debugrendertest2 | 0x252EAEA | 0x004259F0 | ? |
| IsZero | 0x552EB45F | 0x00413930 | ? |
| IntegerEquals | 0x937E192A | 0x00413960 | ? |
| ChecksumEquals | 0x940CDE9C | 0x004139B0 | ? |
| StringEquals | 0x99324B5F | 0x00413A00 | ? |
| ArrayContains | 0xC42CE128 | 0x00413A60 | ? |
| KenTest1 | 0xB0BCBAEC | 0x004259F0 | ? |
| KenTest2 | 0x29B5EB56 | 0x004259F0 | ? |
| CustomSkaterFilenameDefined | 0xEA74BA38 | 0x00413B60 | ? |
| GetCustomSkaterFilename | 0x60F6286 | 0x00413C30 | ? |
| CurrentSkaterIsPro | 0xE3746CCA | 0x00413CF0 | ? |
| EnableEvent | 0x4AA03749 | 0x00413E50 | ? |
| DisableEvent | 0xA9EC8F22 | 0x00413E70 | ? |
| EditingPark | 0x57AC1698 | 0x00413E90 | ? |
| GetParkName | 0x21E80D08 | 0x00413F10 | ? |
| ParkEditorThemeWasSwitched | 0xCD5C8090 | 0x00414020 | ? |
| GetGoalsCompleted | 0x427AB218 | 0x00414080 | ? |
| GetNextLevelRequirements | 0x8F730F1F | 0x00414250 | ? |
| MenuIsShown | 0x12608303 | 0x00414410 | ? |
| MenuIsSelected | 0x51FEE1E5 | 0x00414540 | ? |
| DecksAreSpinning | 0xC3D4D9D4 | 0x00414670 | ? |
| InitializeMemCardFilesMenu | 0x7F12F61D | 0x00414710 | ? |
| SetUpFilesMenu | 0xE3273C1F | 0x0044E860 | ? |
| NoFiles | 0x80AF1DF2 | 0x0044E880 | ? |
| FilesMenuIsSave | 0x856C764E | 0x0044E8A0 | ? |
| EnoughRoomOnCard | 0x4E620891 | 0x00414720 | ? |
| MemCardFileExists | 0xD0689CB5 | 0x00414950 | ? |
| DeleteMemCardFile | 0x456828E1 | 0x00414A70 | ? |
| FormatCard | 0xBFE8CB3C | 0x00414B80 | ? |
| CardIsInSlot | 0x2F18527E | 0x00414C10 | ? |
| CardIsFormatted | 0x52BB1E5 | 0x00414CA0 | ? |
| SaveFailedDueToInsufficientSpace | 0x2A18E6DF | 0x00414D40 | ? |
| CreateDialogBox | 0x7FD75E43 | 0x00415EF0 | ? |
| SaveToMemoryCard | 0x7ABBCF77 | 0x00414FA0 | ? |
| LoadFromMemoryCard | 0x676E5745 | 0x00415880 | ? |
| ForEachIn | 0xC9BAFEBA | 0x00416130 | ? |
| UpdateWheelColor | 0x9D158304 | 0x00416250 | ? |
| ApplyChangeGamma | 0xD4C241A8 | 0x004259F0 | ? |
| MoveMenu | 0x7C255A9E | 0x00416400 | ? |
| AttemptMenuSelect | 0xDDD864F2 | 0x00416560 | ? |
| MakeMenuZoomOn | 0x2D67C4E9 | 0x00416670 | ? |
| MakeMenuPopOffScreen | 0xEBF09105 | 0x00416730 | ? |
| DisplayCorrectDeckSet | 0xCA83DDE3 | 0x004167F0 | ? |
| UpdateCareerInfoMenu | 0xA07104AD | 0x00416890 | ? |
| UpdateSliderInfoMenu | 0x3DEBCE8D | 0x00416DD0 | ? |
| GotParam | 0xCF66717B | 0x00416F20 | ? |
| LaunchCommand | 0xE2280308 | 0x00416F50 | ? |
| JumpToScript | 0xE5278AA2 | 0x00417FD0 | ? |
| GotoPreserveParams | 0xB557CABF | 0x00418030 | ? |
| GotoRandomScript | 0xC2697F40 | 0x00418110 | ? |
| PreloadModel | 0x2D6FD31C | 0x00418610 | ? |
| LaunchPanelMessage | 0xF9F4EF2C | 0x0045B790 | ? |
| LaunchLocalPanelMessage | 0x33EF5062 | 0x0045BBB0 | ? |
| KillMessages | 0x39DF0E9A | 0x0045BD70 | ? |
| ChangeLocalMessage | 0xF1DD0322 | 0x0045BE20 | ? |
| LaunchConsoleMessage | 0x64E61B28 | 0x0045BFE0 | ? |
| FireMenuEvent | 0x322B503D | 0x004D25F0 | ? |
| ToggleViewMode | 0xDD5A3884 | 0x0041CFA0 | ? |
| ToggleRenderMode | 0xAB9BD196 | 0x0041D380 | ? |
| ScreenShot | 0xA766E1BE | 0x0041D410 | ? |
| SetStat | 0xEA8412EC | 0x0041C1A0 | ? |
| LoadFont | 0x3EAD73D2 | 0x004F91D0 | ? |
| UnloadFont | 0x3CC4D027 | 0x004F9250 | ? |
| LoadSprite | 0xB313DBEC | 0x004202B0 | ? |
| UnloadSprite | 0x95073E2F | 0x00420330 | ? |
| ToggleStats | 0x9D095D9F | 0x0041CA60 | ? |
| ToggleMetricItem | 0x36D89318 | 0x0041D020 | ? |
| ToggleMemMetrics | 0x5E0BA48E | 0x0041D0B0 | ? |
| ReplayInit | 0xC821D4EF | 0x004196D0 | ? |
| SetReplayMode | 0x8C5573E7 | 0x00417040 | ? |
| ReplayModeEquals | 0xD152EBFD | 0x00416FB0 | ? |
| LoadCorrectSkaterForReplay | 0x603D65B3 | 0x00419800 | ? |
| LoadSound | 0x2A621572 | 0x004178C0 | ? |
| PlaySound | 0x5151B2B1 | 0x00417BD0 | ? |
| SetSfxReverb | 0xA0370410 | 0x00417CB0 | ? |
| SetSfxVolume | 0x1AAD111 | 0x00417480 | ? |
| SetSfxDropoff | 0xD9BEDFA3 | 0x00417D90 | ? |
| SetTerrainSfxProperties | 0x624CE8D6 | 0x00417E80 | ? |
| SetTerrainParticleProperties | 0x95EAC7BE | 0x00417E40 | ? |
| SetMusicVolume | 0xB3762806 | 0x00417510 | ? |
| PlayTrack | 0x7F3C8993 | 0x00417BA0 | ? |
| SkipMusicTrack | 0x26D49561 | 0x00417810 | ? |
| PauseMusic | 0xCB5D990A | 0x00417560 | ? |
| StopMusic | 0x856E6FB1 | 0x00417550 | ? |
| SetMusicMode | 0xDA248D05 | 0x00417820 | ? |
| SetRandomMode | 0x240D1FA7 | 0x00417860 | ? |
| LoadMusicHeader | 0xE5DBF115 | 0x004175C0 | ? |
| LoadStreamHeader | 0x94FED555 | 0x00417620 | ? |
| StreamIsAvailable | 0xBC34A662 | 0x00417680 | ? |
| AddMusicTrack | 0xD4CAEC3B | 0x00417760 | ? |
| ClearMusicTrackList | 0x1D337C10 | 0x004177E0 | ? |
| LoadStream | 0x76E7EA6E | 0x00417A20 | ? |
| PlayStream | 0x74F14AC3 | 0x00417AD0 | ? |
| StopStream | 0x8CC4648 | 0x00417B70 | ? |
| PauseStream | 0x54311FBA | 0x00417590 | ? |
| PlayMovie | 0xB481835A | 0x00417890 | ? |
| ReadNewExceptions | 0xF33167CE | 0x0041D4A0 | ? |
| SetGameType | 0xD6F4A573 | 0x0043A1A0 | ? |
| TestGameType | 0x8D19975C | 0x0043A220 | ? |
| TestRequestedGameType | 0x3C9D544B | 0x0043A2B0 | ? |
| ChangeLevel | 0x5BE70A4C | 0x0043A320 | ? |
| LaunchLevel | 0x8DF7F1F0 | 0x0043A4C0 | ? |
| RequestLevel | 0x4797640D | 0x0043A530 | ? |
| SetGameState | 0xFA75AF6E | 0x0043A710 | ? |
| Retry | 0xD11FAE1C | 0x0043A610 | ? |
| ResetLevel | 0xCF17872F | 0x0043A690 | ? |
| Create | 0x70291F04 | 0x00419200 | ? |
| Kill | 0xF8D6A996 | 0x00419220 | ? |
| Visible | 0x854F17A6 | 0x00419240 | ? |
| Invisible | 0xCB8B5900 | 0x00419260 | ? |
| Shatter | 0xEEC24148 | 0x00419280 | ? |
| ToggleSkaterCamMode | 0x5BC2E214 | 0x0041CAE0 | ? |
| PlaySkaterCamAnim | 0xE507281C | 0x0041CBC0 | ? |
| SetSkaterCamAnimSkippable | 0x98C307B0 | 0x0041CCF0 | ? |
| SkaterCamAnimFinished | 0xA8D58645 | 0x0041CDC0 | ? |
| SkaterCamAnimHeld | 0x51B83D46 | 0x0041CE80 | ? |
| SetSkaterCamLerpReductionTimer | 0xEDB89987 | 0x0041CF40 | ? |
| SkaterDebugOn | 0xA5283B23 | 0x0041D530 | ? |
| SkaterDebugOff | 0xCECA172C | 0x0041D540 | ? |
| IfDebugOn | 0x6296119C | 0x0041D550 | ? |
| IfDebugOff | 0x95D3071B | 0x0041D560 | ? |
| CD | 0xBA297025 | 0x004259F0 | ? |
| NotCD | 0x2B6D7B32 | 0x00404350 | ? |
| CasArtist | 0xD420B87 | 0x0041D570 | ? |
| NotCasArtist | 0x6D73214C | 0x0041D590 | ? |
| SendFlag | 0xCF705E86 | 0x0041D5D0 | ? |
| ClearFlag | 0x92D8DB50 | 0x0041D5B0 | ? |
| QueryFlag | 0x8188DA83 | 0x0041D5F0 | ? |
| SendException | 0x42A31D8 | 0x0041D610 | ? |
| IsAlive | 0x2712FB96 | 0x0041D660 | ? |
| MakeSkaterGoto | 0xD16453C8 | 0x0041E180 | ? |
| MakeSkaterGosub | 0x83B0C2FB | 0x0041E270 | ? |
| MenuOnScreen | 0xDA829969 | 0x0044A540 | ? |
| LaunchMenuScreen | 0x7EB27010 | 0x0044A480 | ? |
| SetFrontEndPad | 0x302C621C | 0x004259F0 | ? |
| UseBothPadsInFrontEnd | 0x9A1E1070 | 0x004259F0 | ? |
| UseOnePadInFrontEnd | 0x2EE0B3FB | 0x004259F0 | ? |
| ControllerPressed | 0x92886608 | 0x004173A0 | ? |
| ControllerDebounce | 0xB77364D3 | 0x004170E0 | ? |
| FrontEndSetActive | 0x483BC881 | 0x00415630 | ? |
| FrontEndSetInactive | 0xFB102007 | 0x004156A0 | ? |
| SetScreenMode | 0x8E612A79 | 0x00431150 | ? |
| SetScreenModeFromGameMode | 0x55A518C | 0x00424C60 | ? |
| SpawnScript | 0x9EB6E336 | 0x0041E360 | ? |
| SpawnSkaterScript | 0xA3DE8F67 | 0x0041E450 | ? |
| KillSpawnedScript | 0xCD0DC02D | 0x0041E560 | ? |
| PauseSkaters | 0x15DA80AF | 0x0041E5D0 | ? |
| UnPauseSkaters | 0x256D34C1 | 0x0041E6E0 | ? |
| PauseSkater | 0xADE62E | 0x0041E7F0 | ? |
| UnPauseSkater | 0x2E661C1 | 0x0041E880 | ? |
| PauseGame | 0x954F1EEF | 0x0041E910 | ? |
| UnPauseGame | 0x589A71DF | 0x0041E980 | ? |
| PauseClock | 0xB87405D2 | 0x0041E9F0 | ? |
| UnPauseClock | 0x9E60E011 | 0x0041EA60 | ? |
| ShowClock | 0xC056E7B5 | 0x0041EAD0 | ? |
| HideClock | 0x6E70CCED | 0x0041EB40 | ? |
| ResetClock | 0xEB86F5AE | 0x0041EBB0 | ? |
| DoFlash | 0x8D245DE6 | 0x0041ECA0 | ? |
| SetCASViewer | 0x1F6EAF08 | 0x0041EF30 | ? |
| InPreFile | 0x7ADC03F7 | 0x00411610 | ? |
| LoadPreFile | 0xA7684367 | 0x00411690 | ? |
| UnloadPreFile | 0xA523C488 | 0x00411720 | ? |
| StartServer | 0x5AFFDC64 | 0x0041EFC0 | ? |
| SpawnCrown | 0x60830094 | 0x00479E60 | ? |
| SpawnCTF | 0xA2DA0B38 | 0x0046DE80 | ? |
| SpawnBeachball | 0x1C75A965 | 0x0046CC20 | ? |
| SpawnZones | 0xB5300C18 | 0x0047D8C0 | ? |
| SpawnCompass | 0x8B30188F | 0x00478EB0 | ? |
| FindServers | 0x130DE32C | 0x004259F0 | ? |
| JoinServer | 0xA6E8B538 | 0x0041F100 | ? |
| LeaveServer | 0xEA7E9F3F | 0x0041F090 | ? |
| SetNetworkMode | 0xD114F517 | 0x0041F270 | ? |
| SetServerMode | 0xE5DAF23 | 0x004211D0 | ? |
| StartNetworkGame | 0x6CD351C5 | 0x00479010 | ? |
| OverrideGameModeOptions | 0x80547B1E | 0x00434630 | ? |
| ResetCamera | 0xC6248044 | 0x0041ACA0 | ? |
| InitializeTrickMenus | 0x8D316F2D | 0x0041AD30 | ? |
| UninitializeTrickMenus | 0x3A842D5C | 0x0041AD40 | ? |
| PopulateTrickMenus | 0xFFBDA923 | 0x0041AD50 | ? |
| InitializeSFXMenus | 0x44D8C7EF | 0x0041AD60 | ? |
| GetValueFromVolume | 0xC714158B | 0x0041AF40 | ? |
| SetSliderValue | 0xC091EA73 | 0x0041B090 | ? |
| SetVolumeFromValue | 0x9E1A682D | 0x0041AD70 | ? |
| InitializeCASMenus | 0x97033889 | 0x0041B150 | ? |
| AttachNewCASEventHandler | 0x9791E717 | 0x0041B160 | ? |
| UpdateStatsElements | 0x1F8D5DF7 | 0x0041B170 | ? |
| DisableAllCasMenusExcept | 0xA07E6C9F | 0x0041B180 | ? |
| UpdateStatsUI | 0xA5DB2FFD | 0x0041B1B0 | ? |
| ResetSkaterProfile | 0x737B2707 | 0x0041B2B0 | ? |
| ResetDefaultAppearance | 0x34A52B7B | 0x0041B3C0 | ? |
| ResetDefaultTricks | 0x2A7448F7 | 0x0041B430 | ? |
| ResetDefaultStats | 0x94D4AD3C | 0x0041B4A0 | ? |
| RandomizeAppearance | 0xFC9591CD | 0x0041B510 | ? |
| PrintCurrentAppearance | 0x6F967F73 | 0x0041B580 | ? |
| SetNeversoftSkater | 0x193B19E4 | 0x0041B5F0 | ? |
| CurrentProfileIsLocked | 0xE6732702 | 0x0041B740 | ? |
| SetIconTexture | 0xC422FA5E | 0x0041B7C0 | ? |
| MemViewToggle | 0xBC9E4D08 | 0x0041F320 | ? |
| EnableFog | 0x8F4DDD4F | 0x0041A470 | ? |
| DisableFog | 0x5348D273 | 0x0041A4C0 | ? |
| SetFogDistance | 0x55E56963 | 0x0041A510 | ? |
| SetFogColor | 0xB7C6322A | 0x0041A5B0 | ? |
| Change | 0xBFA801DF | 0x0042C760 | ? |
| PreferenceEquals | 0x7F918B79 | 0x0041AB00 | ? |
| SetUIFromPreferences | 0x5AA1483 | 0x0041A670 | ? |
| SetUIFromSkaterProfile | 0xC61B2717 | 0x0041A820 | ? |
| SetPreference | 0xB75C4B7B | 0x0041AAA0 | ? |
| SetPreferencesFromUI | 0x33E554A0 | 0x0041AB70 | ? |
| MemPushContext | 0xEB117FD0 | 0x004259F0 | ? |
| MemPopContext | 0x3417C307 | 0x0041F330 | ? |
| LoadAndSetTexDict | 0xBB2FA591 | 0x0041F340 | ? |
| LoadTexDictModel | 0x522900C2 | 0x0041F3A0 | ? |
| SaveTexDict | 0xB569DD4A | 0x0041F430 | ? |
| ProfileTasks | 0x444A65E7 | 0x0041F480 | ? |
| ToggleConsole | 0x13E70C03 | 0x0041F520 | ? |
| UseNetworkPreferences | 0x1A48A09C | 0x0041F590 | ? |
| StopAllScripts | 0x25A74774 | 0x0041F6E0 | ? |
| SetMenuElementText | 0x830B579C | 0x0041F6F0 | ? |
| MakeTextMenuElementStatic | 0xE1735698 | 0x0041F830 | ? |
| FirstTimeThisIsCalled | 0xA0667921 | 0x0041F8F0 | ? |
| VibrationIsOn | 0x5F1F144E | 0x0041F910 | ? |
| VibrationOff | 0x50786455 | 0x0041F9C0 | ? |
| VibrationOn | 0x73CEE124 | 0x0041F970 | ? |
| EnableActuators | 0xE5EA6372 | 0x0041FA10 | ? |
| AutoKickIsOn | 0x6F0B5715 | 0x0041FAE0 | ? |
| AutoKickOn | 0x1EEF7085 | 0x0041FB40 | ? |
| AutoKickOff | 0xF1C4D6BA | 0x0041FB90 | ? |
| SpinTapsAreOn | 0x848F2D13 | 0x0041FBE0 | ? |
| SpinTapsOn | 0xA483BA67 | 0x0041FC40 | ? |
| SpinTapsOff | 0xBF7A3924 | 0x0041FC90 | ? |
| ConnectToInternet | 0x2E8D6D21 | 0x0041F600 | ? |
| DisconnectFromInternet | 0xCD8FF55 | 0x0041F670 | ? |
| InNetGame | 0xA1DA6FE9 | 0x0041FCE0 | ? |
| DumpScripts | 0x251B5A56 | 0x004259F0 | ? |
| SetSlomo | 0x7068ADEA | 0x0041FDF0 | ? |
| SetArenaSize | 0x3514DEE5 | 0x0041FE20 | ? |
| ToggleNetMetrics | 0xD6C8358D | 0x0041BB90 | ? |
| LoadNextUnlockedPro | 0x9C7410BE | 0x0041FE30 | ? |
| GetCurrentProDisplayInfo | 0xE38BCDA5 | 0x00420000 | ? |
| SetPlayerAppearance | 0x417A0CE5 | 0x00420090 | ? |
| SetParticleSysVisibility | 0x42A4D7F6 | 0x00420170 | ? |
| TogglePlayerNames | 0xE41BC26A | 0x00420240 | ? |
| SetCurrentGameType | 0xE46F078D | 0x004203C0 | ? |
| DumpNetMessageStats | 0x31E0F323 | 0x00420430 | ? |
| NotifyBailDone | 0x31F25B8B | 0x00421250 | ? |
| DisplayLoadingScreen | 0xD02E396F | 0x00421300 | ? |
| HideLoadingScreen | 0x15041EEF | 0x00421350 | ? |
| ParkEditorCommand | 0x3A085D89 | 0x00465A30 | ? |
| ParkEditorGetGapName | 0xA0983C19 | 0x00465AC0 | ? |
| ParkEditorSetGapName | 0x8EDD1D8B | 0x00465B50 | ? |
| IsCustomPark | 0x914EAC05 | 0x00465BE0 | ? |
| IsUnsavedPark | 0xE17DA7D2 | 0x00465C40 | ? |
| ObserveNextSkater | 0xB96A2C53 | 0x004213D0 | ? |
| PrintMemInfo | 0xAE5057CB | 0x004259F0 | ? |
| AnalyzeHeap | 0x18A6ADA4 | 0x004259F0 | ? |
| CareerStartLevel | 0xED9644E7 | 0x004205E0 | ? |
| CareerLevelIs | 0xCBFF3180 | 0x00420720 | ? |
| CareerReset | 0x2CEE1330 | 0x004208D0 | ? |
| SetGoal | 0x36E006E3 | 0x00420950 | ? |
| UnSetGoal | 0x32D0F920 | 0x00420A20 | ? |
| GetGoal | 0xA571BE3E | 0x00420AB0 | ? |
| JustGotGoal | 0xB12E13D0 | 0x00420B50 | ? |
| SetFlag | 0x1BC80657 | 0x00420BF0 | ? |
| UnSetFlag | 0x1FF8F994 | 0x00420CA0 | ? |
| GetFlag | 0x8859BE8A | 0x00420D30 | ? |
| UnlockNextSecret | 0xE98CFEAB | 0x00420E70 | ? |
| JustGotFlag | 0x9C061364 | 0x00420DD0 | ? |
| SetScoreGoal | 0x29CB718D | 0x00421630 | ? |
| ClearScoreGoals | 0x88B1E8AA | 0x004215C0 | ? |
| SetGlobalFlag | 0xFAEB6309 | 0x00420FA0 | ? |
| UnSetGlobalFlag | 0x50D198E2 | 0x00421080 | ? |
| GetGlobalFlag | 0x8E55AF45 | 0x00421110 | ? |
| ProfileEquals | 0xBAEA8F10 | 0x00421440 | ? |
| IsCareerMode | 0x7D873131 | 0x00421540 | ? |
| IsCompetition | 0xF4B4A792 | 0x00420690 | ? |
| EndRun | 0x2B75141F | 0x004216F0 | ? |
| AllowPause | 0x65225B06 | 0x00421740 | ? |
| EnterObserverMode | 0xA3F2B955 | 0x00421360 | ? |
| RefreshServerList | 0xD0BA2864 | 0x004217F0 | ? |
| SetJoinMode | 0xEA9BA87A | 0x004219B0 | ? |
| LaunchEvent | 0x2CB33744 | 0x00421BC0 | ? |
| SwitchToMenu | 0xB1F77F99 | 0x00421A40 | ? |
| PauseGameFlow | 0x1CA4E279 | 0x00421CC0 | ? |
| UnpauseGameFlow | 0xB69E1992 | 0x00421D30 | ? |
| InFrontEnd | 0xC1523F0 | 0x00421DA0 | ? |
| InSplitScreenGame | 0x9CB87E60 | 0x00421E10 | ? |
| GameModeEquals | 0x20985922 | 0x00421F40 | ? |
| OnServer | 0xA330D16C | 0x00421FD0 | ? |
| ShouldEndRun | 0x3AC453CF | 0x00422040 | ? |
| LoadRequestedLevel | 0x61444E64 | 0x004220C0 | ? |
| TogglePanel | 0x68E3E93A | 0x004221C0 | ? |
| InitializeSkaters | 0x2F819A4F | 0x00422250 | ? |
| SkatersAreReady | 0xC3E85CEA | 0x00422300 | ? |
| RestartLevel | 0x7624A53D | 0x00422400 | ? |
| EndRunSelected | 0x267F79D2 | 0x00422470 | ? |
| AllSkatersAreIdle | 0xD51E1989 | 0x004224D0 | ? |
| FirstTrickStarted | 0x2907B087 | 0x00422540 | ? |
| FirstTrickCompleted | 0xA63975E4 | 0x004225B0 | ? |
| SpawnLevelScript | 0x63671D3B | 0x00422620 | ? |
| CalculateFinalScores | 0x89C9A6F2 | 0x00422790 | ? |
| ReinsertSkaters | 0x569F81E | 0x00422880 | ? |
| UnhookSkaters | 0x37367DC4 | 0x00422960 | ? |
| HookUpSkaters | 0x6757A764 | 0x00422A00 | ? |
| ShouldRunIntroScript | 0x3F6A4087 | 0x00422AD0 | ? |
| IntroScriptFinished | 0x69A6E6DC | 0x00422BA0 | ? |
| LoadSkaters | 0x94464097 | 0x00422C10 | ? |
| ToggleScores | 0x832B52CA | 0x00422C80 | ? |
| ApplySplitScreenOptions | 0xC15F3AB1 | 0x00422CF0 | ? |
| ApplyToSkaterProfile | 0x6DDA0FFE | 0x00423B40 | ? |
| ApplyColorToSkaterProfile | 0x10AA4D8B | 0x00423D90 | ? |
| RefreshSkaterColors | 0x36279857 | 0x00423F30 | ? |
| IsTrue | 0x30C0940 | 0x00423FF0 | ? |
| GetCurrentLevel | 0xF08952B6 | 0x00422130 | ? |
| StartCompetition | 0x5B718CC8 | 0x00423090 | ? |
| EndCompetition | 0x27F67BB8 | 0x00423460 | ? |
| CompetitionEnded | 0xFD1BC7B9 | 0x004234D0 | ? |
| StartCompetitionRun | 0x80BF2C9C | 0x004231B0 | ? |
| EndCompetitionRun | 0xFC6F2549 | 0x00423220 | ? |
| StartHorse | 0xFFF9CD3E | 0x00423540 | ? |
| EndHorse | 0xEE822CB8 | 0x004259F0 | ? |
| HorseEnded | 0xA1F37E98 | 0x004235B0 | ? |
| HorseStatusEquals | 0x1081023 | 0x00423620 | ? |
| StartHorseRun | 0x3BF7560C | 0x004236A0 | ? |
| EndHorseRun | 0x5EFD5B36 | 0x00423710 | ? |
| SwitchHorsePlayers | 0xC6B3B44D | 0x00423780 | ? |
| UpdateHorseDisplay | 0xF83ED0C9 | 0x004237F0 | ? |
| ApplyToHorsePanelString | 0xB01D670C | 0x00423810 | ? |
| IsCurrentHorseSkater | 0xB62EC966 | 0x00423940 | ? |
| PanelMessagesOnscreen | 0x9EDEF50E | 0x004239D0 | ? |
| XTriggered | 0x93C44AF4 | 0x00423A40 | ? |
| UsePad | 0xC590C8F7 | 0x00423AB0 | ? |
| ReplayTest | 0xD62A4E97 | 0x004259F0 | ? |
| CreatePanels | 0xCA3B144B | 0x00424020 | ? |
| DeletePanel | 0x4576F631 | 0x004240B0 | ? |
| InMultiplayerGame | 0x850B3CCA | 0x00421ED0 | ? |
| ToggleShadowType | 0x1E59F3C7 | 0x00424120 | ? |
| IsTopJudge | 0x71B6DD8D | 0x004232B0 | ? |
| PlaceIs | 0x4F23C038 | 0x00423340 | ? |
| RoundIs | 0x38E02017 | 0x004233D0 | ? |
| CreateMenu | 0xD01A7842 | 0x00424190 | ? |
| AttachChild | 0xF1E6688E | 0x00424210 | ? |
| CreateAndAttachMenu | 0xAA74F4FD | 0x00424290 | ? |
| AttachEventHandler | 0xF0F72698 | 0x00424320 | ? |
| AttachScript | 0x86E20BC0 | 0x004243A0 | ? |
| SetProperty | 0x87E9E4BB | 0x00424420 | ? |
| SetDefaultProperty | 0xEDFA9285 | 0x004244A0 | ? |
| DestroyElement | 0xAB938D1E | 0x00424520 | ? |
| DepopulateMenu | 0x3457AF8F | 0x004245B0 | ? |
| GameFlow | 0xFB0E23B0 | 0x00424640 | ? |
| SetCompetition | 0x52575E3D | 0x004246D0 | ? |
| AwardStatPoint | 0x18659121 | 0x00424700 | ? |
| ApplyStatChange | 0x6E8747F1 | 0x00424770 | ? |
| AwardSpecialTrickSlot | 0x8A201DB | 0x004247F0 | ? |
| UpdateSkaterStats | 0x498442B6 | 0x00424860 | ? |
| GoalsGreaterThan | 0x219AC99C | 0x0041C760 | ? |
| GoalsEqualTo | 0xC1AAE5E4 | 0x0041C820 | ? |
| MedalsGreaterThan | 0x3CC104F5 | 0x0041C8E0 | ? |
| MedalsEqualTo | 0x33CEC6F2 | 0x0041C9A0 | ? |
| StartServerList | 0x4DC1CE9C | 0x00421860 | ? |
| JoinWithPassword | 0x2D2CFCDC | 0x00424910 | ? |
| TestNetworkSetup | 0xFD5913E3 | 0x004249A0 | ? |
| GetRecordText | 0x8A445094 | 0x004207B0 | ? |
| UpdateRecords | 0x9987C6D4 | 0x00420860 | ? |
| SendChatMessage | 0xABE77D21 | 0x00424AE0 | ? |
| InSlapGame | 0xF3FA8047 | 0x00424B90 | ? |
| LoadPendingPlayers | 0x895819F7 | 0x00424D00 | ? |
| StopServerList | 0xB20324F0 | 0x004218D0 | ? |
| FreeServerList | 0xC56129C4 | 0x00421940 | ? |
| LaunchQueuedScripts | 0x2B7A2085 | 0x00424D70 | ? |
| IsObserving | 0x94DA6B4B | 0x0041FD50 | ? |
| HideMenu | 0x190BC250 | 0x00424DE0 | ? |
| GetInitialsString | 0x9493CD23 | 0x00424E50 | ? |
| SetInitialsString | 0xF0CA7391 | 0x00424EF0 | ? |
| UpdateInitials | 0x91DF5114 | 0x00424F80 | ? |
| NewRecord | 0x1665CF2F | 0x00425020 | ? |
| DumpMenuTree | 0xF3678A3E | 0x00425080 | ? |
| AttachToSkater | 0x6EF5D484 | 0x00425100 | ? |
| TryCheatString | 0x8824FF8D | 0x004251A0 | ? |
| LevelIs | 0x3028488B | 0x00425390 | ? |
| StartNetworkLobby | 0x11A9BB2E | 0x00425420 | ? |
| ObserversAllowed | 0xB0BCD166 | 0x00425490 | ? |
| NumPlayersAllowed | 0xF2BF67C0 | 0x00425500 | ? |
| AutoDNS | 0x6065FAB | 0x004255D0 | ? |
| UsingDefaultMasterServers | 0xCB243D6F | 0x00425680 | ? |
| UsingDHCP | 0x6A8A846D | 0x00425730 | ? |
| InInternetMode | 0x71CCCB15 | 0x004257E0 | ? |
| LoadExecPS2 | 0x2F69716C | 0x004259F0 | ? |
| GameIsOver | 0xF2077387 | 0x00425980 | ? |
| EnteringNetGame | 0x9CD1E601 | 0x00425850 | ? |
| DeviceChosen | 0xA2D0F13E | 0x004258D0 | ? |
| TrickOffAllObjects | 0xE4FD1430 | 0x004259F0 | ? |
| DumpHeaps | 0x17164733 | 0x004259F0 | ? |
| ResetPS2 | 0xD2B7645 | 0x004259F0 | ? |
| ResetHD | 0x47D46626 | 0x004259F0 | ? |
| PAL | 0x6CAD3928 | 0x00404350 | ? |
| English | 0xD37CFDFF | 0x004259F0 | ? |
| QuitGame | 0x65B1B819 | 0x00425A00 | ? |
| SetPrimaryControllerName | 0x90DC7E67 | 0x00425A50 | ? |
| InitializeControllerMenu | 0x58EC2D1C | 0x00425CD0 | ? |
| GameModeChecksumEquals | 0xC7F8CA76 | 0x00425CE0 | ? |
| SetTeamMode | 0x8C292C90 | 0x00481A70 | ? |
| InTeamGame | 0xF4D79FBE | 0x00425E70 | ? |
| ChooseTeam | 0x8CEB7B0C | 0x00481B90 | ? |
| InvokeScreen | 0x717F76A1 | 0x004F1920 | ? |
| CloseScreen | 0x80902103 | 0x004F19E0 | ? |
| RestripWorld | 0xDAC5C487 | 0x00425ED0 | ? |
| MouseShowCursor | 0x37A5DC79 | 0x00425F20 | ? |
| ClipPlaneEnabled | 0x1DE71763 | 0x00425F60 | ? |
| DoDeferredStart | 0xE8A32EFA | 0x004EA140 | ? |
| DoDeferredInternetConnect | 0xEF46DB0A | 0x004DF4A0 | ? |
| DeferredLaunchServer | 0xAF40A638 | 0x004DF590 | ? |
| GameTypePrefEquals | 0x31D1B008 | 0x00425D70 | ? |
| GetVersionNumber | 0x41866721 | 0x00425E10 | ? |
| TestMemberFunction | 0x77484949 | ? | ? |
| ReplaceSkinTexture | 0x7DC8743D | ? | ? |
| SetObjectScale | 0xCB2B1B00 | ? | ? |
| SwitchOnShadow | 0x4F50277C | ? | ? |
| ClearException | 0x66D2E9 | ? | ? |
| SetBalanceTrickParams | 0xEA2A9543 | ? | ? |
| BlendPeriodOut | 0x68C86AEC | ? | ? |
| RightPressed | 0x1D604A9D | ? | ? |
| OnGround | 0x5EA287F2 | ? | ? |
| OnRail | 0xE9851E62 | ? | ? |
| PlayBonkSound | 0x69E457 | ? | ? |
| SpeedLessThan | 0xDD468509 | ? | ? |
| BrakingOn | 0x80C81FC8 | ? | ? |
| CanKickOff | 0xE8DEB0D7 | ? | ? |
| AutoKickIsOff | 0x1BAA1D9 | ? | ? |
| BashOn | 0xD872002D | ? | ? |
| Display | 0xF32E8D5C | ? | ? |
| Rotate | 0xC876ADF3 | ? | ? |
| Move | 0x10C1C887 | ? | ? |
| Released | 0x4BA9EE9 | ? | ? |
| ClearTricksFrom | 0xCB30572D | ? | ? |
| DoNextManualTrick | 0x788F9A4E | ? | ? |
| ClearExtraGrindTrick | 0xAB6B8DD9 | ? | ? |
| ClearPanel_Landed | 0x11CA5C42 | ? | ? |
| BoardRotateAfter | 0x63E93F69 | ? | ? |
| DoBalanceTrick | 0x7E92670C | ? | ? |
| StartBalanceTrick | 0x6CC475B7 | ? | ? |
| SetExceptionThatPreservesBalanceTrick | 0xD9814B93 | ? | ? |
| StartGap | 0x65B9EC39 | ? | ? |
| ClearGapTricks | 0x196772B | ? | ? |
| SetSpecialFriction | 0x5E8D9B80 | ? | ? |
| EndOfRunDone | 0x4C58771E | ? | ? |
| IsGrind | 0xED888655 | ? | ? |
| BailOff | 0x8C3D7864 | ? | ? |
| PitchGreaterThan | 0xA0551543 | ? | ? |
| YawingRight | 0xC8C4D2F4 | ? | ? |
| RollingRight | 0x8DCFE388 | ? | ? |
| BloodOff | 0xC67C18D7 | ? | ? |
| SetGrindTweak | 0x71B993B7 | ? | ? |
| ResetSpin | 0xE50D471E | ? | ? |
| ResetLandedFromVert | 0xF922431 | ? | ? |
| AllowRailTricks | 0x65A559A | ? | ? |
| OnExceptionRun | 0x2C0C9E7B | ? | ? |
| ShouldMongo | 0x3E8EB713 | ? | ? |
| TrickOffObject | 0x36B2BE57 | ? | ? |
| RemoveSkaterFromWorld | 0xBCE85494 | ? | ? |
| Obj_PlayStream | 0xDB05A233 | ? | ? |
| LookAtNode | 0xBFCF3AA3 | ? | ? |
| Obj_ShadowOn | 0xF272C43A | ? | ? |
| Obj_WaitRotate | 0xBDC4C878 | ? | ? |
| Obj_StopRotating | 0xDFBE3DB3 | ? | ? |
| Obj_StopSound | 0x4E4132D6 | ? | ? |
| Obj_RotY | 0x7C242A0B | ? | ? |
| Obj_LookAtNodeStored | 0xA5A2D218 | ? | ? |
| Obj_RandomPathMode | 0x434EA1FB | ? | ? |
| Obj_LookAtRelPos | 0x33DF698F | ? | ? |
| Obj_MoveToPos | 0x84EC6600 | ? | ? |
| Obj_SetConstantHeight | 0xAA3CB476 | ? | ? |
| Obj_SetPathAcceleration | 0xD6697AD0 | ? | ? |
| Obj_StartAlongPath | 0xBD6C6807 | ? | ? |
| Obj_SetAnimCycleMode | 0x58C52F64 | ? | ? |
| Obj_AnimComplete | 0x2889C6C9 | ? | ? |
| Obj_ExceptionTriggered | 0x88E5C865 | ? | ? |
| Die | 0xC6870028 | ? | ? |
| Obj_FlagNotSet | 0x53EBEE03 | ? | ? |
| Obj_KillSpawnedScript | 0xFBD89CD5 | ? | ? |
| Obj_ObjectInRadius | 0x67660FE5 | ? | ? |
| Obj_VarSet | 0x7BF06083 | ? | ? |
| Obj_VarDec | 0xE14A50B1 | ? | ? |
| Obj_VarLE | 0x8C112320 | ? | ? |
| Obj_VarEQ | 0x47094C14 | ? | ? |
| Obj_EnableScaling | 0x347FF11B | ? | ? |
| BouncyObj_PlayerCollisionOn | 0xF9055D81 | ? | ? |
