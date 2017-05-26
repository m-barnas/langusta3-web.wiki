SQL statements:

- Creates **word** table:

CREATE TABLE word (
  id BIGSERIAL PRIMARY KEY,
  infinitive TEXT NOT NULL,
  pattern TEXT,
  declined_value TEXT NOT NULL,
  word_class TEXT,
  grammatical_gender TEXT,
  number TEXT,
  grammatical_case TEXT
);

- Imports data from **path_to_data.csv** into the **word** table:

COPY word(infinitive, pattern, declined_value, word_class, grammatical_gender, number, grammatical_case) FROM 'path_to_data.csv' delimiter '#' csv NULL AS 'NULL_VALUE';
