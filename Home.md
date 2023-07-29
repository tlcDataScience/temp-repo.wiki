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
