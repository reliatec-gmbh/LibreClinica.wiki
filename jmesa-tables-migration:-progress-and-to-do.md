| # | Table (short name)                                        | Including page<br>(URL suffix) | Progress | Factory class |
|---|-----------------------------------------------------------|---|---|---|
| 0 | `userLogins` *(already migrated — reference case)*        | `/AuditUserActivity` | implemented | `AuditUserLoginTableFactory` |
| 1 | `findSubjects`<br>(Subject Matrix table 1)                | `/ListStudySubjects`<br>`/MainMenu`<br>`/ChangeStudy` | implemented | `ListStudySubjectTableFactory` |
| 2 | `listDiscNotes`                                           | `/ListDiscNotesSubjectServlet`<br>*(unreachable: probably dead code)* | **do not implement** | `ListDiscNotesSubjectTableFactory` |
| 3 | `studyAuditLogs`                                          | `/StudyAuditLog` | implemented | `StudyAuditLogTableFactory` |
| 4 | `listNotes`                                               | `/ViewNotes` | implemented | `ListNotesTableFactory` |
| 5 | `ruleAssignments`                                         | `/ViewRuleAssignment` | implemented | `ViewRuleAssignmentTableFactory` |
| 6 | `listEventsForSubject`<br>(Subject Matrix table 2)        | `/ListEventsForSubjects?defId=...` | implemented | `ListEventsForSubjectTableFactory` |
| 7 | `listSubjects` (admin)                                    | `/ListSubject` | implemented | `ListSubjectTableFactory` |
| 8 | `listDiscNotesForCRF`                                     | `/ListDiscNotesForCRFServlet?defId=...` | ***do not implement?*** (apparently not reachable via UI) | `ListDiscNotesForCRFTableFactory` |
| 9 | `studyStatistics`                                         | `/MainMenu`<br>`/ChangeStudy` | implemented | `StudyStatisticsTableFactory` |
| 10 | `studySiteStatistics`                                     | `/MainMenu`<br>`/ChangeStudy` | implemented | `SiteStatisticsTableFactory` |
| 11 | `studySubjectStatusStatistics`                            | `/MainMenu`<br>`/ChangeStudy` | implemented | `StudySubjectStatusStatisticsTableFactory` |
| 12 | `subjectEventStatusStatistics`                            | `/MainMenu`<br>`/ChangeStudy` | implemented | `EventStatusStatisticsTableFactory` |
| 13 | `scheduledJobs`                                           | `/pages/listCurrentScheduledJobs` | implemented | `ScheduledJobTableFactory` |
| 14 | `databaseChangeLogs` *(inline)*                           | `/AuditDatabase` | implemented | *No factory class. Built inline in method*<br>`AuditDatabaseServlet`<br>`.renderAuditDatabaseTable(...)` |
| 15 | `studies` *(inline)*                                      | `/ViewCRF?module=admin&crfId=...` | implemented | *No factory class. Built inline in method*<br>`ViewCRFServlet`<br>`.renderStudiesTable(...)` |
| 16 | `sdv` *(inline)*<br>"View by Event CRF" tab               | `/pages/viewAllSubjectSDVtmp?studyId=...` | implemented | *No factory class. Built inline in method*<br>`SDVUtil`<br>`.renderEventCRFTableWithLimit(...)` |
| 17 | `sdv` *(inline)*<br>"View by Study Subject ID" (isolated) | `/pages/viewAllSubjectSDV?studyId=...&studySubjectId=...` | ***do not implement?*** (apparently not reachable via UI) | *No factory class. Built inline in method*<br>`SDVUtil`<br>`.renderSubjectsTableWithLimit(...)` |
| 18 | `sdv` *(inline)*<br>—                                     | *(no page, probably dead code)* | **do not implement** | *No factory class. Built inline in method*<br>`SDVUtil`<br>`.renderSubjectsAggregateTable(...)` |
| 19 | `s_sdv`<br>"View by Study Subject ID" tab                 | `/pages/viewSubjectAggregate?studyId=...` |  implemented | `SubjectIdSDVFactory` |


## Migration strategy & to-do list

### Migration strategy

The purpose of the "jmesa replacement" project is

- primarily, to remove the legacy jmesa library from the codebase, as this library is blocking the whole LibreClinica project to move to newer Java versions (e.g., Java 11 to 17): to achieve this, all jmesa-based tables must be rewritten without using jmesa;

- secondarily, along the way, to improve and modernise the functionality and design of the tables.

For the sake of a gradual and safe migration and for a limited period of time, the old jmesa tables will coexist with the new "LCTable library"-based tables.

In order to proceed *as quickly as possible* towards a jmesa-free codebase, we aim to carry out the migration with the smallest possible amount of rewriting:

1. existing code not directly related to table rendering, e.g. code for fetching the data to be displayed from the DB or for sorting and filtering this data, will be used without modification by the new tables;

2. the new tables will largely replicate the functionality and design of the old tables.

Both measures 1 and 2 imply that, initially, some suboptimal features or (occasionally) even bugs of the old tables may be transferred to the new tables. This is intentional and, to some degree, acceptable in view of the primary goal, i.e., the quick removal of the jmesa library. However, these problems must be dealt with as soon as possible when the migration is completed (at that point there will be, for example, no constraints due to the coexistence with jmesa).

The following to-do list is to keep track of such preexisting issues, as well as other issues whose implementation is deferred.

### To-do list

#### 0. `"userLogins"`

1. improve client-side timestamp validation (to be more understandable and maintainable)
2. localisation (of specific features of this table)

#### 2. `"findSubjects"` (Subject Matrix table 1)

1. improve table layout: the variable number and unpredictable width of the columns can cause problems depending on the specific structure of a study (e.g. number of events, event occurrences, length of event names, etc.) - possible measures to address this:
    1. more flexible "hidden columns": in the old table, one can switch between displaying a basic subset of columns and the full set (all columns); in the new table, it should be possible to switch on and off the display of each column individually
    2. abbreviated header names: use ellipsis (`...`) in header names that are very long and show tooltip when hovering over header, instead of making the whole column wider to fit the header (particularly annoying when the actual column data does not take much space)

#### 3. `"studyAuditLogs"` ("View Study Log")

1. open audit log for a study participant using a regular link instead of popup window?<br>(this would allow to open an audit log in a new tab, allowing to view multiple audit logs simultaneously, while currently opening a second audit log replaces the first one in the popup window)

#### 6. `"listEventsForSubject"` (Subject Matrix table 2)

1. the internal name of the "Event Date" column in the `ListEventsForSubjectTableFactory` class for configuring the jmesa table should be `"event.date"`, not `"studySubject.createdDate"` (which does not make sense for this column): as soon as the migration is completed and the jmesa table is going to be removed, this column name should be changed to `"event.date"` in the LCTable-based table (but not yet, to avoid unnecessary changes in the `lc-develop` branch)
2. improve table layout: analogous remarks as in section 2 for `"findSubjects"` table
3. further layout problem: lists of multiple **event occurrences as independent vertical "mini-tables"** within cells are problematic (suboptimal in several ways: the horizontal alignment of "sub-rows" corresponding to a same event occurrence within a study subject row cannot be enforced between columns; problem with sorting event occurrences, see item 4 below)
4. **sorting by event date** is not meaningfully implemented (*preexisting bug in legacy jmesa table*): clicking "Event Date" column header results in sorting the study subjects "macro-rows" by study subject label, rather than any sorting related to event dates in any way (as a user would normally expect) — note that, given the "special" structure of this table (with "mini-tables" for the event occurrences of a study subject, see item 3 above), it not even clear what the semantics of sorting by "event date" should be:
    1. sorting of the study subject rows by earliest event occurrence?
    2. sorting of the study subject rows by latest event occurrence?
    3. secondary sorting of the event occurrences of each study subject within the respective study subject row?
    4. something else? (but certainly not storing study subjects by study subject label, as currently done)

   Therefore, this feature has been *deactivated* in the migrated table
5. **filtering by event date** does not work at all (*preexisting bug in legacy jmesa table*): therefore, this feature has been *deactivated* in the migrated table

#### 7. `"listSubjects"` admin ("Administer Subjects")

1. The date filter does not fully work as it should: certain incorrect dates (e.g. `10-abc-2026`, where the middle part consists of 3 letters but is not a correct month, or even `10-sep-2026` where only the case is not what is expected) are accepted by the validator, but cause *no filtering* at all. In such case one would expect that either the validation clearly fails or that an empty set of results is returned (because no date in the table literally matches). Furthermore, the validator should be more tolerant and accept correct months regardless of case (e.g. `Sep`, `sep`, `SEP`, or even `sEp`, should all be accepted).

#### General issues (concerning the LCTable library, not individual tables)

1. localisation (of generic table features): implemented with one exception
   - locale-dependent date validation (as in "listSubjects" or "studyAuditLogs") is still to be done
2. improved "hidden columns" features (see remarks in section 2, `"findSubjects"` table)
3. if a filter is defined on a hidden column while the column was displayed, and then that column is hidden again, the user does not see that there is a filter active (this is dangerous, because the user may not notice that some records are hidden): add a **warning sign** (perhaps next to the "Clear filter" button), possibly with a tooltip showing the hidden filters
4. layout improvement: columns should be made wider, when necessary, to completely show the value of the filters (at least for the Select filters); furthermore, not showing the arrow on the right of the Select filter would help to fully display the filter selection
5. some new feature has to be devised to properly accommodate the need for hierarchical structures, without using hacks like the "vertical mini-tables" of the `"listEventsForSubject"` table (see section 6): this feature could be based on some special layout, cell grouping, expandable cells ("accordion" UI), or the like, but (whatever the solution is) it should library-generated according to an appropriate pattern, not *ad hoc* hand-coded in the individual table
