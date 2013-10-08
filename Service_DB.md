### Service Datenbank

**Check for orphaned children in table SG_HF_CONTENT**

Every row in SG_HF_MAIN (parent) must have one row in SG_HF_CONTENT (child).
In rare cases, it may be possible, that a row in SG_HF_MAIN has no child in SG_HF_CONTENT. E.g by a error while deleting rows. With this sql, you can search those rows: 

<pre><code>SELECT r.SG_HF_ID, r.SG_HF_CONT_ID, r.SG_HF_CONTENT_ID, r.SG_HF_TIME
FROM SG_HF_MAIN r
left outer join
SG_HF_CONTENT m
on r.SG_HF_CONTENT_ID = m.SG_HF_CONT_ID
where
m.SG_HF_CONT_ID is null</code></pre>
