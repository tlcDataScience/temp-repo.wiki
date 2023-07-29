Welcome to the temp-repo wiki!
```sql
SELECT TE.Id AS TaxEntityId, TEI.IdentifierNumber, TEN.Name
FROM TaxEntity TE
JOIN TaxEntityIdentifier TEI ON TE.Id = TEI.TaxEntityId
JOIN TaxEntityName TEN ON TE.Id = TEN.TaxEntityId
WHERE TE.Id IN (
    SELECT TaxEntityId
    FROM TaxEntityIdentifier
    GROUP BY TaxEntityId
    HAVING COUNT(DISTINCT IdentifierNumber) = 1
)
AND TE.Id IN (
    SELECT TaxEntityId
    FROM TaxEntityName
    GROUP BY TaxEntityId
    HAVING COUNT(*) >= 1
);
```


```sql
SELECT 
    te.Id AS TaxEntityId,
    tei.IdentifierNumber,
    tei.IsPrimary,
    ten.Name,
    CASE
        WHEN te.Id IS NULL THEN 'Invalid: Missing entry in TaxEntity'
        WHEN tei.Id IS NULL THEN 'Invalid: Missing entry in TaxEntityIdentifier'
        WHEN ten.Id IS NULL THEN 'Invalid: Missing entry in TaxEntityName'
        WHEN COUNT(tei_primary.Id) > 1 THEN 'Invalid: Multiple IsPrimary records for the same TaxEntityId'
        WHEN COUNT(DISTINCT tei.Id) <> COUNT(tei.IdentifierNumber) THEN 'Invalid: Duplicate IdentifierNumber with different ids in TaxEntityIdentifier'
        ELSE 'Valid'
    END AS datastatus
FROM
    TaxEntity te
LEFT JOIN
    TaxEntityIdentifier tei ON te.Id = tei.TaxEntityId
LEFT JOIN
    TaxEntityName ten ON te.Id = ten.TaxEntityId
LEFT JOIN
    TaxEntityIdentifier tei_primary ON tei.TaxEntityId = tei_primary.TaxEntityId AND tei_primary.IsPrimary = 1
GROUP BY
    te.Id, tei.IdentifierNumber, tei.IsPrimary, ten.Name;
```