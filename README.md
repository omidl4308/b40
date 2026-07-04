# b40
SELECT
    date_trunc('day', block_time) AS day,
    COUNT(*) AS tx_count,
    'Base' AS chain
FROM base.transactions
GROUP BY 1

UNION ALL

SELECT
    date_trunc('day', block_time) AS day,
    COUNT(*) AS tx_count,
    'Linea' AS chain
FROM linea.transactions
GROUP BY 1

ORDER BY day;
