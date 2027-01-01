deps = [
  core_dep,
  gee_dep,
  m_dep,
  icu_uc_dep,
  pangocairo_dep
]


if with_portal
  if libportal_dep.found()
      deps += libportal_dep
  endif
  if libportal_gtk4_dep.found()
      deps += libportal_gtk4_dep
  endif
endif


if with_evolution
  if libedataserver_dep.found()
      deps += libedataserver_dep
  endif
endif

if with_goa
    if goa_dep.found()
        deps += goa_dep
    endif
endif


sources = files(
  'App.vala',
  'MainWindow.vala',
  'ViewWindow.vala',

  'Objects/Backup.vala',
  'Services/ActionManager.vala',
  'Services/Api.vala',
  'Services/Notification.vala',
  'Services/TimeMonitor.vala',
  'Services/DBusServer.vala',
    'Services/BackupManager.vala',
  'Services/MigrateFromPlanner.vala',
  'Services/ExportService.vala',
  'Services/ProductivityService.vala',

  'Utils/TaskUtils.vala',

  'Layouts/Sidebar.vala',
  'Layouts/FilterPaneModel.vala',
  'Layouts/FilterPaneChild.vala',
  'Layouts/FilterPaneRow.vala',
  'Layouts/ProjectRow.vala',
  'Layouts/SectionRow.vala',
  'Layouts/SectionFooter.vala',
  'Layouts/ItemBase.vala',
  'Layouts/ItemRow.vala',
  'Layouts/TaskDrag.vala',
  'Layouts/ItemSortFilter.vala',
  'Layouts/ItemBoard.vala',
  'Layouts/LabelRow.vala',
  'Layouts/ItemSidebarView.vala',
  'Layouts/SectionBoard.vala',
  'Layouts/HeaderBar.vala',
  'Layouts/SidebarSourceRow.vala',
  'Layouts/SidebarLabelRow.vala',

  'Widgets/ColorPickerRow.vala',
  'Widgets/MagicButton.vala',
  'Widgets/EditableTextView.vala',
  'Widgets/SyncButton.vala',
  'Widgets/MultiSelectToolbar.vala',
  'Widgets/TaskEditor.vala',
  'Widgets/TaskHeader.vala',
  'Widgets/TaskMenu.vala',
  'Widgets/TaskPage.vala',
  'Widgets/TaskSelection.vala',
  'Widgets/LabelsFlow.vala',
  'Widgets/LabelsSummary.vala',
  'Widgets/ScrolledWindow.vala',
  'Widgets/ProductivityMiniWidget.vala',
  'Widgets/ReorderChild.vala',
  'Widgets/FilterFlowBox.vala',
  'Widgets/FilterFlowBoxChild.vala',
  'Widgets/BypassResolveSwitchRow.vala',
  'Widgets/IgnoreSSLSwitchRow.vala',
  'Widgets/ClientCertificateRow.vala',
  'Widgets/Attachments.vala',
  'Widgets/AttachmentRow.vala',
  'Widgets/ItemChangeHistoryRow.vala',
  'Widgets/ErrorView.vala',
  'Widgets/CompletedTaskRow.vala',
  'Widgets/ItemDetailCompleted.vala',
  'Widgets/ItemDetailSubtasks.vala',
  'Widgets/PinnedItemsBox.vala',
  'Widgets/TranslationRow.vala',
  'Widgets/NewVersionPopup.vala',
  'Widgets/ProjectItemRow.vala',
  'Widgets/SectionItemRow.vala',
  'Widgets/ComboWrapRow.vala',
  'Widgets/ViewTitle.vala',

  'Views/Project/Project.vala',
  'Views/Project/ProjectShortcuts.vala',
  'Views/Project/List.vala',
  'Views/Project/Board.vala',
  'Views/Today.vala',
  'Views/Label/Label.vala',
  'Views/Label/Labels.vala',
  'Views/Label/LabelSourceRow.vala',
  'Views/Filter.vala',

  'Views/Scheduled/Scheduled.vala',
  'Views/Scheduled/ScheduledSection.vala',
  'Views/Scheduled/ScheduledDay.vala',
  'Views/Scheduled/ScheduledRange.vala',
  'Views/Scheduled/ScheduledMonth.vala',
  'Views/Scheduled/ScheduledOverdue.vala',

  'Dialogs/Project.vala',
  'Dialogs/Section.vala',
  'Dialogs/Label.vala',
  'Dialogs/QuickAdd.vala',
  'Dialogs/ManageSectionOrder.vala',
  'Dialogs/ProjectPicker.vala',
  'Dialogs/ManageProjects.vala',
  'Dialogs/DatePicker.vala',
  'Dialogs/LabelPicker.vala',
  'Dialogs/ItemChangeHistory.vala',
  'Dialogs/ErrorDialog.vala',
  'Dialogs/CompletedTasks.vala',
  'Dialogs/ProductivityReport/ProductivityReport.vala',
  'Dialogs/ProductivityReport/SummarySection.vala',
  'Dialogs/ProductivityReport/ProductivitySection.vala',
  'Dialogs/ProductivityReport/StatCard.vala',
  'Dialogs/ProductivityReport/HeatMap.vala',

  'Dialogs/QuickFind/QuickFind.vala',
  'Dialogs/QuickFind/QuickFindItem.vala',
  'Dialogs/QuickFind/QuickFindSectionSorter.vala',
  'Dialogs/QuickFind/QuickFindFactory.vala',
  'Dialogs/QuickFind/Synapse.vala',

  'Dialogs/Preferences/PreferencesWindow.vala',
  'Dialogs/Preferences/Pages/BasePage.vala',
  'Dialogs/Preferences/Pages/Backup.vala',
  'Dialogs/Preferences/Pages/Sidebar.vala',
  'Dialogs/Preferences/Pages/Appearance.vala',
  'Dialogs/Preferences/Pages/HomeView.vala',
  'Dialogs/Preferences/Pages/General.vala',
  'Dialogs/Preferences/Pages/QuickAdd.vala',
  'Dialogs/Preferences/Pages/Accounts/Accounts.vala',
  'Dialogs/Preferences/Pages/Accounts/NextcloudSetup.vala',
  'Dialogs/Preferences/Pages/Accounts/CalDAVSetup.vala',
  'Dialogs/Preferences/Pages/Accounts/TodoistSetup.vala',
  'Dialogs/Preferences/Pages/Accounts/GoogleTasksSetup.vala',
  'Dialogs/Preferences/Pages/Accounts/SourceView.vala',
  'Dialogs/Preferences/Pages/Accounts/InboxPage.vala'
)

if with_evolution
    sources += 'Widgets/EventRow.vala'
    sources += 'Widgets/EventsList.vala'
    sources += 'Dialogs/CalendarSync.vala'
    sources += 'Dialogs/Preferences/Pages/CalendarEvents.vala'
endif

if is_windows
  # if Windows build, prepare the resource file

  # process the resource file (inject version number)
  winrc_conf = configuration_data()
  winrc_conf.set('version', meson.project_version().replace('.', ',') + ',0')
  winrc_file = configure_file(
      input: files('../data/io.github.alainm23.planify.rc.in'),
      output: 'io.github.alainm23.planify.rc',
      configuration: winrc_conf
  )

  # apply Windows resource file (icon and metadata) to the executable
  sources += import('windows').compile_resources(winrc_file)
endif

app = executable(
  application_id,
  sources,
  asresources,
  config_file,
  dependencies: deps,
  install: true,
  win_subsystem: (with_win_console) ? 'console' : 'windows'
)

# on Windows, run the script to put all necessary files in build/dist
if is_windows
  win_dist = custom_target(
    'win-dist',
    input: '../build-aux/windows-build.sh',
    output: 'some.txt',
    command: [
      'sh',
      '@INPUT@'
    ],
    install: false,
    build_by_default: true,
    depends: app
  )
endif

# Keep this target in src so Vala preserves the paths of identically named files.
test_ui_memory = executable(
  'test-ui-memory',
  join_paths(meson.project_source_root(), 'test/test-ui-memory.vala'),
  join_paths(meson.project_source_root(), 'test/ui-memory-scenarios.vala'),
  join_paths(meson.project_source_root(), 'test/test-task-utils.vala'),
  sources,
  asresources,
  config_file,
  dependencies: deps,
  vala_args: ['--main=PlanifyUITests.main'],
  install: false
)

# Opt-in review workloads, controlled through isolated fixture-local IPC files.
executable(
  'test-ui-review',
  join_paths(meson.project_source_root(), 'test/ui-review-scenarios.vala'),
  sources, asresources, config_file,
  dependencies: deps,
  vala_args: ['--main=PlanifyUIReview.main'],
  install: false,
  build_by_default: false
)

# Run explicitly under a profiler against disposable generated fixtures.
executable(
  'test-ui-transitions',
  join_paths(meson.project_source_root(), 'test/ui-transition-profile.vala'),
  sources, asresources, config_file,
  dependencies: deps,
  vala_args: ['--main=PlanifyTransitionProfile.main'],
  install: false,
  build_by_default: false
)

