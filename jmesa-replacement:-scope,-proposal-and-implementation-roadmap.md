# LibreClinica jmesa-replacement: project scope, design proposal and implementation roadmap

Author: Giuseppe Del Castillo (independent consultant, working for ReliaTec GmbH on LibreClinica)
<br>
Created: 2026-05-23
<br>
Last update: 2026-06-09

## Summary

The replacement of `jmesa` with a more modern and actively maintained table-rendering solution is a long-standing work item in LibreClinica ([issue #74](https://github.com/reliatec-gmbh/LibreClinica/issues/74) in the GitHub LibreClinica project).

This document outlines the scope of the project, evaluates implementation alternatives and proposes a solution, with an example of how to implement it in one of the existing tables. Finally, a roadmap for the implementation of the remaining tables is sketched.

## Chapter 1: scope of the project

The LibreClinica codebase contains at the time of writing (23.05.2026) a total of 55 Java files with `jmesa` dependencies, consisting of 14778 lines of code (see [Appendix A](#appendix-a-java-files-with-jmesa-dependencies) for the full list), making up 

- 4.33% of the total Java code of LibreClinica (341171 lines), and
- 12.08% of the Java code of the LibreClinica web application, i.e. the `web/` project folder (122309 lines).

Not all 14778 lines are necessarily directly related to the rendering of tables, but this gives an idea of the size of the codebase that is affected by the use of `jmesa`.

To find all `jmesa`-based tables, the calls to the `org.jmesa.facade.TableFacade.render()` method (used by `jmesa` to render the HTML for the tables) were identified. There are altogether 27 such calls, which are found in the methods listed in the following table. All data is related to [this commit](https://github.com/reliatec-gmbh/LibreClinica/tree/6ede6d6d210ce0487d2aafe18d0443ffde2d4c3a). The first entry in the table is a special case, as it relates to conversion of table contents to CSV format. The remaining entries should correspond to **26 jmesa tables rendered in the Web UI**.

| # | package (`org.akaza.openclinica.`...) | class | method | line | containing page URL<br>(`http://localhost:8080/`<br>`LibreClinica/`...) | Web UI                                               |
|---|---------------------------------------|-------|--------|------|----------------------------------------------------|------------------------------------------------------|
| 1 | `control`     | `AbstractTableFactory` | `exportCSVTable(HttpServletRequest, HttpServletResponse, String)` | 107  |                                                    |                                                      | 
| 2 | `control` | `MainMenuServlet` | `setupStudySubjectStatusStatisticsTable()` | 254  |                                                    |                                                      |
| 3 | `control` | `MainMenuServlet` | `setupSubjectEventStatusStatisticsTable()` | 265  |                                                    |                                                      |
| 4 | `control` | `MainMenuServlet` | `setupStudySiteStatisticsTable()` | 275  |                                                    |                                                      |
| 5 | `control` | `MainMenuServlet` | `setupStudyStatisticsTable()` | 286  |                                                    |                                                      |
| 6 | `control` | `MainMenuServlet` | `setupListStudySubjectTable()` | 308  |                                                    |                                                      | 
| 7 | `control.admin` | `AuditDatabaseServlet` | `renderAuditDatabaseTable(List<DatabaseChangeLogBean>)` | 110  |                                                    |                                                      |
| 8 | `control.admin` | `AuditUserActivityServlet` | `processRequest()` | 53   | AuditUserActivity                                  | Tasks > Administration > Users > Audit User Activity |
| 9 | `control.admin` | `ListSubjectServlet` | `processRequest()` | 68   |                                                    |                                                      |
| 10 | `control.admin` | `ViewCRFServlet` | `renderStudiesTable(List<StudyBean>)` | 206  |                                                    |                                                      |
| 11 | `control.login` | `ChangeStudyServlet` | `setupStudySubjectStatusStatisticsTable()` | 325  |                                                    |                                                      |
| 12 | `control.login` | `ChangeStudyServlet` | `setupSubjectEventStatusStatisticsTable()` | 336  |                                                    |                                                      |
| 13 | `control.login` | `ChangeStudyServlet` | `setupStudySiteStatisticsTable()` | 346  |                                                    |                                                      |
| 14 | `control.login` | `ChangeStudyServlet` | `setupStudyStatisticsTable()` | 357  |                                                    |                                                      |
| 15 | `control.login` | `ChangeStudyServlet` | `setupListStudySubjectTable()` | 379  |                                                    |                                                      |
| 16 | `control.managestudy` | `ListDiscNotesForCRFServlet` | `processRequest()` | 196  |                                                    |                                                      |
| 17 | `control.managestudy` | `ListDiscNotesSubjectServlet` | `processRequest()` | 168  |                                                    |                                                      |
| 18 | `control.managestudy` | `ListEventsForSubjectsServlet` | `processRequest()` | 124  |                                                    |                                                      |
| 19 | `control.managestudy` | `StudyAuditLogServlet` | `processRequest()` | 66   |                                                    |                                                      |
| 20 | `control.managestudy` | `ViewNotesServlet` | `processRequest()` | 208  |                                                    |                                                      |
| 21 | `control.submit` | `ListStudySubjectsServlet` | `createTable()` | 143  |                                                    |                                                      |
| 22 | `control.submit` | `ViewRuleAssignmentNewServlet` | `createTable()` | 122  |                                                    |                                                      |
| 23 | `controller` | `ScheduledJobController` | `listScheduledJobs(HttpServletRequest, HttpServletResponse)` | 180  |                                                    |                                                      |
| 24 | `controller` | `SDVController` | `viewSubjectAggregateHandler(HttpServletRequest, HttpServletResponse, int)` | 123  |                                                    |                                                      |
| 25 | `web.table.sdv` | `SDVUtil` | `renderEventCRFTableWithLimit(HttpServletRequest, int, String)` | 664  |                                                    |                                                      |
| 26 | `web.table.sdv` | `SDVUtil` | `renderSubjectsTableWithLimit(HttpServletRequest, int, int)` | 742  |                                                    |                                                      |
| 27 | `web.table.sdv` | `SDVUtil` | `renderSubjectsAggregateTable(int, HttpServletRequest)` | 1205 |                                                    |                                                      |

**TBD:** complete the "map" of LibreClinica tables shown above (some input from LibreClinica experts, e.g. @oba-reliatec, and/or additional work is needed to fill in the missing information in the above table).

## Chapter 2: evaluation of potential solutions and proposal

There are, roughly speaking, two main approaches to replace `jmesa` in LibreClinica:

- SSR (server-side rendering): the HTML for the tables is generated on the server, similar to the current implementation with `jmesa`;

- CSR (client-side rendering): a JavaScript library renders the tables in the browser, with the server providing data through REST APIs.

In practice, these two approaches are not a binary choice (100% server or 100% client). Pragmatic solutions often contain elements of both approaches.

The following two solutions, representative of the two approaches, were evaluated (with respect to the SSR approach, other solutions, namely thymeleaf and j2html, were also evaluated and discarded: no reasoning is given here for brevity and time, but can be provided upon request):

- **HtmlFlow** + **HTMX** (SSR):
    - Java-library [HtmlFlow](https://htmlflow.org/) on the server for generating the HTML for the tables
    - JavaScript [HTMX](https://htmx.org/) library for dynamic replacement of HTML fragments within pages<br> (to avoid full page reloads and achieve interactivity)

- **DataTables** (CSR): a client-side rendering solution using the [DataTables](https://datatables.net/) library, which renders the tables in the browser and relies on REST APIs provided by the server to fetch the data.

Both approaches are not pure SSR or CSR:

- HTMX, while based on server-side rendering of HTML, is a client library running in the browser which allows for the dynamic replacement of HTML fragments within the page in response to events (user interaction), without the need for full page reloads: in this way, interactive features like live filtering of the data displayed in the table (as the user types in the search box) can be implemented; 

- DataTables has two operating modes, client-side and server-side:
    - in *client-side mode*, the entire dataset is loaded into the browser and rendered by DataTables: in this mode, the server only has to provide the dataset and the DataTables library takes care of everything else: this mode is, essentially, 100% CSR;
    - in *server-side mode*, DataTables relies on the REST APIs to fetch the data from the server in chunks (pagination): in this case the pagination, filtering, and sorting must be performed by the server, while the browser is still responsible for the HTML rendering of the table (page) and for the UI controls.

In practice, DataTables would be used in *server-side mode* (client mode is not suitable for large tables and the pagination/filtering/sorting machinery is already implemented in core LibreClinica anyway).

Therefore, in the end, the two approaches are not completely different:

- commonalities:
    - server (not client) is responsible for pagination/filtering/sorting;
    - client performs partial reloads on demand (AJAX-style);

- differences:
    - the *final HTML rendering* of table data happens on server for HtmlFlow+HTMX, on client for DataTables;
    - accordingly, there are different client-server interfaces:
        - HtmlFlow+HTMX: client gets HTML directly from client via HTTP (standard web);
        - DataTables: client fetches table data according to a DataTables-specific protocol based on REST API;
    - DataTables is specifically for *table rendering*; HtmlFlow+HTMX is not, i.e. the HTML table rendering must be implemented (this is what `jmesa` currently does).

Unfortunately, no valid modern open-source alternatives to jmesa could be identified for server-side rendering of tables in Java. This implies that:

1. if SSR approach is chosen, part of the table rendering functionalities of jmesa have to be re-implemented using HtmlFlow+HTMX;
2. if CSR approach is chosen, on the other hand, a DataTables-specific REST API (for each table) has to be implemented for data exchange.

It is hard to precisely estimate the implementation effort required by the two approaches.

Implementing a table-rendering library is certainly going to involve more work than implementing a simple REST API.

However, the effort for the DataTables-specific REST API must be multiplied by the number of jmesa tables (one REST API for each table). Furthermore, these REST APIs are only for the purpose of providing data to DataTable via a specific protocol and cannot be reused as general-purpose REST APIs (i.e. implementing them does not save work later).

On the other hand, the work done to implement a table-rendering library can be reused for all tables. Furthermore, a self-developed table-rendering library could be more easily adapted to LibreClinica-specific requirements, if necessary.

Besides the question of the implementation effort required, the SSR approach has various advantages in the context of LibreClinica (in the author's opinion):

1. continuity: it is much closer to the current approach, therefore probably less disruptive;

2. simpler network interface: use existing HTML-based web interface (8080 on localhost), no need to implement and expose additional REST endpoints;

3. URL with parameters matches the state of the table (filters, sorting, pagination): easier to bookmark and share specific views of the data;

4. precise control over the generated HTML code: this may, for example, facilitate the transition by reproducing the HTML structure of the current jmesa tables (as far as possible and appropriate);

5. easier to test: as the server directly returns the HTML code for the tables, tables could be tested (at least partially) by verifying the content of HTTP responses, e.g. using `curl` or Python script to compare it against database contents -- no need for a browser or other JavaScript execution environment (note: in the CSR approach, on the other hand, the tables only materialize on the browser);

6. security (general): server has full control over the generated HTML, client passively displays HTML (with the exceptions of a few simple interactive effects or actions) -- as there is less code running on the browser, the corresponding attack surface is reduced;

7. security (library-specific): with respect to XSS prevention, HtmlFlow is better than DataTables --HtmlFlow uses typing quite strictly not only to enforce syntactically correct HTML, but also to prevent the direct use of strings: strings can only be inserted into HTML using a 'text' method, which always escapes the passed string; if escaping is not desired in a certain context, the user must explicitly use 'raw' (thus becoming aware of the potential danger) -- in DataTables, instead, all strings must be escaped explicitly and individually, which is easy to forget or overlook.

Therefore, it is proposed to adopt the SSR approach described above using HtmlFlow and HTMX for its implementation.


## Chapter 3: implementation example (`AuditUserActivity`)

To illustrate the proposed solution, the "Audit User Activity" table found in page `http://localhost:8080/LibreClinica/AuditUserActivity` (see *row 8 of table in Chapter 1*) was chosen for a pilot implementation.

To be precise, `AuditUserActivity` is not a table, but a page containing one single table created with the `AuditUserLoginTableFactory` class. Therefore, this table should actually be called the "AuditUserLogin" table, but for simplicity (since it's the only table on the page) we identify it with the page and simply call it "AuditUserActivity" table.

The source files that, directly or indirectly, contribute to the implementation of the "Audit User Activity" table are:<br><br>

| File | Role | Function | Needs change immediately | Needs change later<br>(cleanup phase once jmesa replacement is completed) | Direct jmesa dependency<br>(via `import`) |
|------|------|----------|-------------------------|-------------------------------------------------------------|----|
| `web/…/control/admin/AuditUserActivityServlet.java`      | Servlet — entry point: triggers rendering of the table when request is received, calls the factory                                 | request processing  | yes                     | yes: remove transitional jmesa rendering path               | no |
| `web/…/control/admin/AuditUserLoginTableFactory.java`    | Table factory — jmesa table configuration for AuditUserActivity table, derived from `AbstractTableFactory` (see below)             | table configuration | no                      | yes: remove completely                                      | yes |
| `web/…/control/AbstractTableFactory.java`                | Base factory class — generic, used by many jmesa tables of LibreClinica                              | table configuration | no                      | yes: remove completely                                                 | yes |
| `web/…/webapp/WEB-INF/jsp/admin/auditUserActivity.jsp`   | JSP view:<br>- HTML template for rendering whole web page<br>- includes AuditUserActivity table via `auditUserLoginHtml` attribute | web page rendering  | optionally              | yes: remove jmesa-related parts of it (scripts, styles)     | no |
| `core/…/dao/hibernate/AuditUserLoginDao.java`            | DAO — supplies data to the table                                                                                                   | data access | no                      | no                                                          | no |
| `core/…/dao/hibernate/AuditUserLoginFilter.java`         | Filter — translates jmesa `Limit` filters into Hibernate criteria                                                                  | data access | no                      | no                                                          | no |
| `core/…/dao/hibernate/AuditUserLoginSort.java`           | Sort — translates jmesa `Limit` sorts into Hibernate criteria                                                                      | data access | no                      | no                                                          | no |
| `core/…/domain/technicaladmin/AuditUserLoginBean.java`   | Entity — one row in the table                                                                                                      | data access | no                      | no                                                          | no |

Note that the jmesa dependency is fully contained within `AbstractTableFactory` (shared base class) and `AuditUserLoginTableFactory` (feature-specific table configuration). All other files are jmesa-free.

The classes related to data access (see "Function" column in the table above) are used in the `AuditUserLoginTableFactory` to fill the table with data. They are not to be changed, but any replacement implementation will have to use them to create queries and retrieve the data to fill the table.

Other jmesa-based tables in LibreClinica are expected to have a similar structure.


### Where the jmesa hooks Are

#### Hook 1 — jmesa reads the HTTP request
**`AbstractTableFactory.java`, lines 59–61**

```java
public TableFacade getTableFacadeImpl(HttpServletRequest request, HttpServletResponse response) {
    return new TableFacadeImpl(getTableName(), request);
}
```

This is where jmesa's `TableFacadeImpl` is instantiated with the raw `HttpServletRequest`. From this point jmesa autonomously reads all request parameters for pagination, sorting, filtering, and export type — without any further manual parsing.


#### Hook 2 — jmesa renders and writes HTML back
**`AuditUserActivityServlet.java`, `processRequest()` method**

```java
String auditUserLoginHtml = factory.createTable(request, response).render();
request.setAttribute("auditUserLoginHtml", auditUserLoginHtml);
forwardPage(Page.AUDIT_USER_ACTIVITY);
```

`render()` is the jmesa call that produces the complete HTML string for the table (including toolbar, pagination controls, column headers, filter row, and data rows). The result is stored as a request attribute and forwarded to the JSP.

The full lifecycle inside `createTable()` (in `AbstractTableFactory`) is:

```
getTableFacadeImpl()          ← Hook 1: jmesa binds to the HTTP request
  → setStateAttr()            ← restores previous pagination/filter state
  → setDataAndLimitVariables()← reads Limit, queries DB, calls tableFacade.setItems()
  → configureTableFacade()    ← sets export types, registers custom FilterMatchers
  → configureColumns()        ← defines columns, cell editors, filter editors
  → setMaxRowsIncrements()
  → configureTableFacadePostColumnConfiguration() ← sets Toolbar
  → configureTableFacadeCustomView() ← sets View
.render()                     ← Hook 2: jmesa produces the HTML string
```

#### Hook 3 — JSP outputs the rendered string
**`auditUserActivity.jsp`**

The table is embedded into the HTML of the `AuditUserActivity` page using the `auditUserLoginHtml` attribute, which contains a string with HTML of table rendered by jmesa, see the following extract from `auditUserActivity.jsp`:
```jsp
...

<jsp:useBean id="now" class="java.util.Date" />
<P><I><fmt:message key="server_time_info" bundle="${resword}"/> <fmt:formatDate value="${now}" pattern="yyyy-MM-dd hh:mm"/>.</I></P>
<div id="auditUserLoginDiv">
    <form  action="${pageContext.request.contextPath}/AuditUserActivity">
        <input type="hidden" name="module" value="admin">
        <input type="hidden" name="crfId" value="${crf.id}">
        ${auditUserLoginHtml}
    </form>
</div>

...
```

The JSP contains no jmesa logic. It simply prints the HTML rendered by jmesa that was placed into `${auditUserLoginHtml}` by the servlet.

### How to switch to a different table implementation

To replace the jmesa table with a different implementation, it is sufficient to change the `processRequest()` method of the `AuditUserActivityServlet` class.

**Old (jmesa)**
```
    protected void processRequest() throws Exception {
        AuditUserLoginTableFactory factory = new AuditUserLoginTableFactory();
        factory.setAuditUserLoginDao(getAuditUserLoginDao());
        String auditUserLoginHtml = factory.createTable(request, response).render();
        request.setAttribute("auditUserLoginHtml", auditUserLoginHtml);
        forwardPage(Page.AUDIT_USER_ACTIVITY);
    }
```

**Old (jmesa) + new, in parallel**

```
    protected void processRequest() throws Exception {
        String lcTableRendering = System.getenv("LC_TABLE_RENDERING");
        // Use JMesa rendering only when LC_TABLE_RENDERING is explicitly set to "jmesa"
        if (lcTableRendering != null && lcTableRendering.equalsIgnoreCase("jmesa")) {
            request.setAttribute("tableRenderingMode", "jmesa");
            // ---- old code from previous version of processRequest for the jmesa version
            AuditUserLoginTableFactory factory = new AuditUserLoginTableFactory();
            factory.setAuditUserLoginDao(getAuditUserLoginDao());
            String auditUserLoginHtml = factory.createTable(request, response).render();
            request.setAttribute("auditUserLoginHtml", auditUserLoginHtml);
        } else {
            request.setAttribute("tableRenderingMode", "htmlflow");
            // ---- new table implementation
            AuditUserLoginTable table = new AuditUserLoginTable();
            table.setAuditUserLoginDao(getAuditUserLoginDao());
            String auditUserLoginHtml = table.render(request);
            request.setAttribute("auditUserLoginHtml", auditUserLoginHtml);
        }
        forwardPage(Page.AUDIT_USER_ACTIVITY);
    }
```

Note that the name of table configuration method `AuditUserLoginTable()` (table constructor) for the new implementation is derived from the name of factory method used in the `jmesa` implementation, without the `Factory` suffix. By using this naming convention, the relationship between the two is immediately evident.


### Transitional period: both implementations in parallel

To facilitate testing and reduce risk the old jmesa-based implementation of tables and the new implementation will coexist for a transitional period (as can be seen from the code snippet above).

Whether jmesa or the new implementation is used by LibreClinica for rendering tables depends on the value of the `LC_TABLE_RENDERING`:

- to use jmesa:<br>`LC_TABLE_RENDERING=jmesa`

- to use the new implementation:<br>`LC_TABLE_RENDERING=htmlflow`





## Chapter 4: remaining work and next steps ("implementation roadmap")

The following work is needed to complete the replacement of `jmesa` in LibreClinica and can be divided into appropriate work packages:

1. complete the table in Chapter 1 to build a complete "map" of the jmesa tables in LibreClinica

2. for each table in the map, identify the relevant files/classes as done in Chapter 3 for the AuditUserActivity table

3. for each table in the map, implement a replacement table (see also Chapter 3 for an example)

4. for each table in the map, unit-test the replacement table

5. after all replacement tables are implemented and unit-tested: overall regression test 

6. after successful regression testing: cleanup of the jmesa remains<br>(see column "Needs change later ..." in the table of Chapter 3 for example based on AuditUserActivity table)

As the tables are independent from each other, steps 2-4 can be divided into work packages up to "single table" granularity (although it may make sense to group activities related to a number of related tables, e.g. tables included in a single page, in a single work package).

It should be discussed whether the merging into the 'lc-develop' branch should happen at the very end (consistent and fully tested state, but very large change) or gradually (probably less disruptive, but involves having some mix of jmesa and non-jmesa tables during transitional period).




## Appendices

### Appendix A: Java files with jmesa dependencies

`grep -rl --include="*.java" jmesa | xargs wc -l`:

```
    27 web/src/main/java/org/akaza/openclinica/web/table/sdv/SubjectStatusMatcher.java
    25 web/src/main/java/org/akaza/openclinica/web/table/sdv/SdvStatusMatcher.java
    32 web/src/main/java/org/akaza/openclinica/web/table/sdv/SdvStatusFilter.java
    27 web/src/main/java/org/akaza/openclinica/web/table/sdv/SDVRequirementMatcher.java
    34 web/src/main/java/org/akaza/openclinica/web/table/sdv/CrfStatusFilter.java
   434 web/src/main/java/org/akaza/openclinica/web/table/sdv/SubjectIdSDVFactory.java
    35 web/src/main/java/org/akaza/openclinica/web/table/sdv/CrfStatusMatcher.java
    40 web/src/main/java/org/akaza/openclinica/web/table/sdv/SubjectStatusFilter.java
    38 web/src/main/java/org/akaza/openclinica/web/table/sdv/SDVRequirementFilter.java
  1499 web/src/main/java/org/akaza/openclinica/web/table/sdv/SDVUtil.java
   154 web/src/main/java/org/akaza/openclinica/web/table/scheduledjobs/ScheduledJobTableFactory.java
   102 web/src/main/java/org/akaza/openclinica/controller/helper/table/SDVToolbarSubject.java
   118 web/src/main/java/org/akaza/openclinica/controller/helper/table/SDVToolbar.java
   504 web/src/main/java/org/akaza/openclinica/controller/SDVController.java
   264 web/src/main/java/org/akaza/openclinica/controller/ScheduledJobController.java
   157 web/src/main/java/org/akaza/openclinica/control/admin/EventStatusStatisticsTableFactory.java
   261 web/src/main/java/org/akaza/openclinica/control/admin/ViewCRFServlet.java
   144 web/src/main/java/org/akaza/openclinica/control/admin/StudySubjectStatusStatisticsTableFactory.java
   147 web/src/main/java/org/akaza/openclinica/control/admin/SiteStatisticsTableFactory.java
   141 web/src/main/java/org/akaza/openclinica/control/admin/StudyStatisticsTableFactory.java
   218 web/src/main/java/org/akaza/openclinica/control/admin/AuditUserLoginTableFactory.java
   366 web/src/main/java/org/akaza/openclinica/control/admin/ListSubjectTableFactory.java
   129 web/src/main/java/org/akaza/openclinica/control/admin/AuditDatabaseServlet.java
    48 web/src/main/java/org/akaza/openclinica/control/DefaultView.java
    80 web/src/main/java/org/akaza/openclinica/control/StudySubjectStatusView.java
   280 web/src/main/java/org/akaza/openclinica/control/managestudy/StudyAuditLogTableFactory.java
   329 web/src/main/java/org/akaza/openclinica/control/managestudy/ViewNotesServlet.java
  1106 web/src/main/java/org/akaza/openclinica/control/managestudy/ListEventsForSubjectTableFactory.java
   191 web/src/main/java/org/akaza/openclinica/control/managestudy/ListEventsForSubjectTableToolbar.java
   669 web/src/main/java/org/akaza/openclinica/control/managestudy/EventCrfLayerBuilder.java
   256 web/src/main/java/org/akaza/openclinica/control/AbstractTableFactory.java
    40 web/src/main/java/org/akaza/openclinica/control/DropdownFilter.java
    77 web/src/main/java/org/akaza/openclinica/control/EventStatusView.java
    49 web/src/main/java/org/akaza/openclinica/control/XmlView.java
    67 web/src/main/java/org/akaza/openclinica/control/OCTableFacadeImpl.java
    80 web/src/main/java/org/akaza/openclinica/control/ListStudyView.java
   110 web/src/main/java/org/akaza/openclinica/control/DefaultActionsEditor.java
    60 web/src/main/java/org/akaza/openclinica/control/OCCsvViewExporter.java
    80 web/src/main/java/org/akaza/openclinica/control/StatisticsView.java
    80 web/src/main/java/org/akaza/openclinica/control/DefaultToolbar.java
   828 web/src/main/java/org/akaza/openclinica/control/submit/ListDiscNotesForCRFTableFactory.java
   184 web/src/main/java/org/akaza/openclinica/control/submit/ListStudySubjectTableToolbar.java
   193 web/src/main/java/org/akaza/openclinica/control/submit/ListDiscNotesSubjectTableToolbar.java
   945 web/src/main/java/org/akaza/openclinica/control/submit/ViewRuleAssignmentTableFactory.java
   164 web/src/main/java/org/akaza/openclinica/control/submit/ListDiscNotesForCRFTableToolbar.java
   685 web/src/main/java/org/akaza/openclinica/control/submit/ListNotesTableFactory.java
  1363 web/src/main/java/org/akaza/openclinica/control/submit/ListStudySubjectTableFactory.java
   137 web/src/main/java/org/akaza/openclinica/control/submit/ViewRuleAssignmentTableToolbar.java
   756 web/src/main/java/org/akaza/openclinica/control/submit/ListDiscNotesSubjectTableFactory.java
   286 web/src/main/java/org/akaza/openclinica/control/submit/ListNotesTableToolbar.java
   371 web/src/main/java/org/akaza/openclinica/control/submit/DiscNotesSubjectStatisticsFactory.java
    78 web/src/main/java/org/akaza/openclinica/control/StudyStatisticsView.java
    56 web/src/main/java/org/akaza/openclinica/control/XmlViewExporter.java
    63 core/src/main/java/org/akaza/openclinica/service/managestudy/ViewNotesSortCriteria.java
   171 core/src/main/java/org/akaza/openclinica/service/managestudy/ViewNotesFilterCriteria.java
 14778 total
```
(55 files)

