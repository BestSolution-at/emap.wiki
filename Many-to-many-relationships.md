This a sample how to use a many-to-many relationship in Emap. 

The entities involved are a FileActivity and FileRole. 
Do not forget to create a opposite relationship in your EMF model in order to be able to generate the DDL.


```

entity FileRole {
...
activities => resolve FileActivity.selectAllForRole( SID) FileActivity.filePersonList on FILEACTIVITY_FILEROLE.FK_FILEROLE
...


queries {
...
	  selectAllForFileActivity(long rSid) {
	  	default FileRole FROM "FILE_ROLE" WHERE "FK_FILE_PERSON_LIST = ${rSid}" 
	  }

entity FileActivity {
...
fileRoleList	=> resolve FileRole.selectAllForFileActivity( SID ) FileRole.activities on FILEACTIVITY_FILEROLE.FK_FILEACTIVITY,
... 
 queries {
...
	  selectAllForRole(long rSid) {
	  ``	defa ult F> ileActivity FROM "FILE_ACTIVITY" WHERE "FK_FILE = ${rSid}``" ``
``	 }
}

```
