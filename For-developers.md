To make the application work, you need to have a database filled with our morphological data and have your **datasource** configured. 

If you do not feel good in this area, follow provided steps and you will be able to use, without any change, configuration file included in the application. Otherwise, do it on your own, all data is provided in [k1.csv](https://raw.githubusercontent.com/m-barnas/langusta3-web/master/persistence/src/main/resources/cz/fi/muni/PB138/dictionary/generated/k1.csv).

#### Installation PostgreSQL:

Firstly, [download](https://www.postgresql.org/download/) PostgreSQL package according to your operating system.
It is easy to install and many tutorials are available on [Google](https://www.google.com/) or [YouTube](https://www.youtube.com/):  
 - for [Windows](https://www.youtube.com/watch?v=iBJ2Y_n6hXU)
 - for [Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)

#### User and database creation:

Open pgAdmin tool, which is included in the installation.

Then create:
- a new user named **langusta3user** with privileges to login and with password **langusta3passwd**.  
  (Login/Group Roles > Create > Login/Group Role...) 

- a new database named **langusta3db** with the langusta3user as the owner.  
  (Databases > Create > Database...)

Now, you need to fill the database with data provided in [k1.csv](https://raw.githubusercontent.com/m-barnas/langusta3-web/master/persistence/src/main/resources/cz/fi/muni/PB138/dictionary/generated/k1.csv).

My preferred sql console is [DataGrip](https://www.jetbrains.com/datagrip/) for such operations. PgAdmin is incredibly slow and gets used to not accomplish the operation. 

Download and open the DataGrip.

 - Create a new PostgreSQL datasource  
 (+ -> Data Source -> PostgresSQL)  
 Host: localhost  
 Port: 5432  
 Database: langusta3db  
 User: langusta3user  
 Password: langusta3passwd  
 URL: jdbc:postgresql://localhost:5432/langusta3db  
 Driver: PostgreSQL  

You can now test you connection by clicking on test button.

SQL statements:

- Creates **word** table in public schema:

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

- Imports data from **path_to_k1.csv** into the **word** table:

COPY word(infinitive, pattern, declined_value, word_class, grammatical_gender, number, grammatical_case) FROM 'path_to_k1.csv' delimiter '#' csv NULL AS 'NULL_VALUE';


#### Building langusta3 web app

After cloning langunsta3-web from git run from command line (alternatively you can use some build tools from idea, netbeans etc.):

**mvn clean install** -- in dirrectory langusta3-web 
**mvn tomcat7:run** -- in directory web

After successfull build of application and successfull start of tomcat you can check if application is running typing **http://localhost:8080/PB138** in browser. Now you should see simple page with text **Langusta3**.


## Rest Api for pattern

For testing you can use some Rest tool like Postman.
Rest is accessible through http://localhost:8080/PB138/langusta3/

#### Find pattern by name

Link: **http://localhost:8080/PB138/langusta3/pattern/{id-of-pattern}**
Method: **GET**

This return json object with information about pattern.

For example **http://localhost:8080/PB138/langusta3/pattern/tetanus** return:

```    
{  
  "wordClass": "Noun", 
  "id": "tetanus",  
  "parent": "tetanus", 
  "conditionLists": [  
    { 
      "conditionString": "t + y + f + u + s",
      "basechanges": {
        "2": [
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          },
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "t + y + f",
      "basechanges": {
        "1": [
          {
            "no": 1,
            "operationType": "Append",
            "value": "u",
            "charno": null
          },
          {
            "no": 1,
            "operationType": "Append",
            "value": "s",
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "t + e + t + a + n + u + s",
      "basechanges": {
        "2": [
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          },
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "t + e + t + a + n",
      "basechanges": {
        "1": [
          {
            "no": 1,
            "operationType": "Append",
            "value": "u",
            "charno": null
          },
          {
            "no": 1,
            "operationType": "Append",
            "value": "s",
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "d + e + t + r + i + t + u + s",
      "basechanges": {
        "2": [
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          },
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "d + e + t + r + i + t",
      "basechanges": {
        "1": [
          {
            "no": 1,
            "operationType": "Append",
            "value": "u",
            "charno": null
          },
          {
            "no": 1,
            "operationType": "Append",
            "value": "s",
            "charno": null
          }
        ]
      },
      "lemma": true
    }
  ],
  "formList": [
    {
      "base": 1,
      "suffix": "",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Nominative"
      }
    },
    {
      "base": 2,
      "suffix": "",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Nominative"
      }
    },
    {
      "base": 2,
      "suffix": "u",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Genitive"
      }
    },
    {
      "base": 2,
      "suffix": "u",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Dative"
      }
    },
    {
      "base": 2,
      "suffix": "",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Accusative"
      }
    },
    {
      "base": 2,
      "suffix": "us",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Accusative"
      }
    },
    {
      "base": 2,
      "suffix": "e",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Vocative"
      }
    },
    {
      "base": 2,
      "suffix": "u",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Locative"
      }
    },
    {
      "base": 2,
      "suffix": "em",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Instrumental"
      }
    },
    {
      "base": 2,
      "suffix": "y",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Nominative"
      }
    },
    {
      "base": 2,
      "suffix": "ů",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Genitive"
      }
    },
    {
      "base": 2,
      "suffix": "ům",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Dative"
      }
    },
    {
      "base": 2,
      "suffix": "y",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Accusative"
      }
    },
    {
      "base": 2,
      "suffix": "y",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Vocative"
      }
    },
    {
      "base": 2,
      "suffix": "ech",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Locative"
      }
    },
    {
      "base": 2,
      "suffix": "y",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Instrumental"
      }
    }
  ],
  "allPossibleBasechanges": {
    "1": [
      {
        "no": 1,
        "operationType": "Append",
        "value": "u",
        "charno": null
      },
      {
        "no": 1,
        "operationType": "Append",
        "value": "s",
        "charno": null
      }
    ],
    "2": [
      {
        "no": 2,
        "operationType": "Chop",
        "value": null,
        "charno": null
      },
      {
        "no": 2,
        "operationType": "Chop",
        "value": null,
        "charno": null
      }
    ]
  }
}
```

Where:
```
  "wordClass": "Noun",
  "id": "tetanus",
  "parent": "tetanus",
```

Is basic info about pattern. Every pattern can have parent but if id equals parent or parent is null or empty than pattern doesn't have any parent.

```
"conditionLists": [
    {
      "conditionString": "t + y + f + u + s",
      "basechanges": {
        "2": [
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          },
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "t + y + f",
      "basechanges": {
        "1": [
          {
            "no": 1,
            "operationType": "Append",
            "value": "u",
            "charno": null
          },
          {
            "no": 1,
            "operationType": "Append",
            "value": "s",
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "t + e + t + a + n + u + s",
      "basechanges": {
        "2": [
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          },
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "t + e + t + a + n",
      "basechanges": {
        "1": [
          {
            "no": 1,
            "operationType": "Append",
            "value": "u",
            "charno": null
          },
          {
            "no": 1,
            "operationType": "Append",
            "value": "s",
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "d + e + t + r + i + t + u + s",
      "basechanges": {
        "2": [
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          },
          {
            "no": 2,
            "operationType": "Chop",
            "value": null,
            "charno": null
          }
        ]
      },
      "lemma": true
    },
    {
      "conditionString": "d + e + t + r + i + t",
      "basechanges": {
        "1": [
          {
            "no": 1,
            "operationType": "Append",
            "value": "u",
            "charno": null
          },
          {
            "no": 1,
            "operationType": "Append",
            "value": "s",
            "charno": null
          }
        ]
      },
      "lemma": true
    }
  ],
```

List of conditions. 

```
 {
      "conditionString": "t + y + f",
      "basechanges": {
        "1": [
          {
            "no": 1,
            "operationType": "Append",
            "value": "u",
            "charno": null
          },
          {
            "no": 1,
            "operationType": "Append",
            "value": "s",
            "charno": null
          }
        ]
      },
      "lemma": true
    },
```    

One condition. If end of word or the whole word is equal to given conditionString and lemma is true than word belongs to given pattern. If end of word or the whole word is equal to given conditionString and lemma is false than word can't belong to given pattern. Condition also contains map of basechanges. Key is number and value is list of basechanges. If word meets given condition than word base is changed by given basengenchanges. Condition can have more basechanges but also can have zero basechanges. If word have zero basechanges than base of word remains same.

```
{
   "no": 1,
   "operationType": "Append",
   "value": "u",
   "charno": null
}
```

One basechange. No is id of basechange. If more than one basechange have same no than they belong to same list of basechanges. OperationType is type of operation with given word. 

OperationType can be:

Append - add value at the end of word.
Chop - removes last character.
SoftenB - N/A
SoftenA - N/A
Shorten - N/A


Value - have significance when operation type is Append.
Charno - negative number which specify where, from end of the given word, should be change.  

```
"formList": [
    {
      "base": 1,
      "suffix": "",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Nominative"
      }
    },
    {
      "base": 2,
      "suffix": "",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Nominative"
      }
    },
    {
      "base": 2,
      "suffix": "u",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Genitive"
      }
    },
    {
      "base": 2,
      "suffix": "u",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Dative"
      }
    },
    {
      "base": 2,
      "suffix": "",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Accusative"
      }
    },
    {
      "base": 2,
      "suffix": "us",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Accusative"
      }
    },
    {
      "base": 2,
      "suffix": "e",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Vocative"
      }
    },
    {
      "base": 2,
      "suffix": "u",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Locative"
      }
    },
    {
      "base": 2,
      "suffix": "em",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Singular",
        "grammaticalCase": "Instrumental"
      }
    },
    {
      "base": 2,
      "suffix": "y",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Nominative"
      }
    },
    {
      "base": 2,
      "suffix": "ů",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Genitive"
      }
    },
    {
      "base": 2,
      "suffix": "ům",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Dative"
      }
    },
    {
      "base": 2,
      "suffix": "y",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Accusative"
      }
    },
    {
      "base": 2,
      "suffix": "y",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Vocative"
      }
    },
    {
      "base": 2,
      "suffix": "ech",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Locative"
      }
    },
    {
      "base": 2,
      "suffix": "y",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Instrumental"
      }
    }
  ],
```

List of forms for given pattern. List of forms is sorted which means that we don`t need any sorting for frontend.

```
  {
      "base": 2,
      "suffix": "ech",
      "formInfo": {
        "wordClass": "Noun",
        "grammaticalGender": "MasculineInanimate",
        "number": "Plural",
        "grammaticalCase": "Locative"
      }
    },
```
One form where base is base of word which we use for given form. It matches key of basechange list which means which list of basechanges we choose for given form. Basechanges you can extract from allPossibleBasechanges. Special situation is when you have base 1 and in allPossibleBasechanges doesn't contain key 1. Than base is infinitive of word. Suffix is suffix for given base. Form info contain basic info about form.

```
"allPossibleBasechanges": {
    "1": [
      {
        "no": 1,
        "operationType": "Append",
        "value": "u",
        "charno": null
      },
      {
        "no": 1,
        "operationType": "Append",
        "value": "s",
        "charno": null
      }
    ],
    "2": [
      {
        "no": 2,
        "operationType": "Chop",
        "value": null,
        "charno": null
      },
      {
        "no": 2,
        "operationType": "Chop",
        "value": null,
        "charno": null
      }
    ]
  }
```

List of allPossibleBasechanges. It has significance for form list. 

#### Find all patterns

Link: **http://localhost:8080/PB138/langusta3/pattern/findall**
Method: **GET**

List of all patterns. Format of pattern is specified above.





