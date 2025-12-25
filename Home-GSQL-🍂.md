
<img width="280" height="280" alt="IMG_7686" src="https://github.com/user-attachments/assets/18eee28b-3957-4664-844b-4e0068c14df2" />

> **GSQL - powered By gopu.inc**

*GSQL est une surcouche Python moderne pour SQLite qui ajoute un shell interactif, un cache intelligent, et des outils de productivité à la robustesse de SQLite.*


## Caractéristiques principales

· ✅ Shell interactif avec auto-complétion et historique
· ✅ Cache LRU pour des performances accrues
· ✅ Compatibilité totale SQLite - utilisez vos bases existantes
· ✅ Commandes spéciales (.tables, STATS, VACUUM)
· ✅ Gestion d'erreurs avancée avec suggestions

## Statut actuel

· Version : 3.9.7 (Beta Active)
· Support : Python 3.8+
· Plateformes : Linux, macOS, Windows, Docker
· Licence : MIT

---

## 📥 Installation

Méthodes d'installation

1. Via pip (recommandé)

```bash
# Installation standard
pip install gsql

# Mise à jour
pip install --upgrade gsql

# Installation avec extras
pip install gsql[dev]      # Pour le développement
pip install gsql[test]     # Pour les tests
```

2. Via Conda

```bash
# Depuis le canal gopu-inc
conda install -c gopu-inc gsql

# Création d'environnement
conda create -n gsql-env -c gopu-inc gsql
conda activate gsql-env
```

3. Depuis les sources

```bash
# Cloner le dépôt
git clone https://github.com/gopu-inc/gsql.git
cd gsql

# Installation en mode développement
pip install -e .

# Installation avec toutes les dépendances
pip install -e .[all]
```

4. Via Docker

```bash
# Image officielle
docker pull ceoseshell/gsql:latest

# Exécution interactive
docker run -it ceoseshell/gsql

# Avec volume persistant
docker run -it -v $(pwd)/data:/data ceoseshell/gsql --db-path /data/mydb.db
```

Vérification de l'installation

```bash
# Vérifier la version
python -c "import gsql; print(f'GSQL version: {gsql.__version__}')"

# Tester le shell
gsql --version

# Vérifier les modules installés
python -c "from gsql.database import Database; print('Import OK')"
```

---

## 🚀 Démarrage rapide

Mode Shell Interactif

```bash
# Lancer le shell GSQL
gsql

# Avec une base de données spécifique
gsql mydatabase.db

# En mode verbose
gsql --verbose

# Afficher l'aide
gsql --help
```

Commandes Shell disponibles

```sql
-- Commandes spéciales GSQL
.tables                 -- Liste toutes les tables
.schema table_name      -- Affiche le schéma d'une table
.stats                  -- Affiche les statistiques
.vacuum                 -- Optimise la base de données
.help                   -- Affiche l'aide
.exit ou .quit          -- Quitte le shell

-- Commandes SQL standard (via SQLite)
SELECT * FROM sqlite_master;
SELECT * FROM users WHERE id = 1;
CREATE TABLE logs (id INT, message TEXT);
INSERT INTO logs VALUES (1, 'test');
```

Mode Script Python

```python
from gsql.database import Database

# 1. Initialisation
# En mémoire (pour les tests)
db = Database(db_path=":memory:")

# Fichier persistant
db = Database(db_path="myapp.db")

# Avec options avancées
db = Database(
    db_path="production.db",
    base_dir="~/.gsql",          # Répertoire de configuration
    buffer_pool_size=100,        # Taille du cache
    enable_wal=True,             # Mode WAL (recommandé)
    auto_recovery=True,          # Récupération automatique
    create_default_tables=False  # Ne pas créer les tables par défaut
)

# 2. Opérations de base
# Créer une table
db.execute("""
    CREATE TABLE IF NOT EXISTS users (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        username TEXT UNIQUE NOT NULL,
        email TEXT,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
    )
""")

# Insérer des données
db.execute(
    "INSERT INTO users (username, email) VALUES (?, ?)",
    ["alice", "alice@example.com"]
)

# Requêter avec paramètres
result = db.execute(
    "SELECT * FROM users WHERE username LIKE ?",
    params=["a%"],
    use_cache=True  # Active le cache pour cette requête
)

# Afficher les résultats
print(f"Trouvé {result['count']} utilisateur(s)")
for row in result['rows']:
    print(f"- {row['id']}: {row['username']} ({row['email']})")

# 3. Fermeture propre
db.close()
```

Exemple complet avec gestion d'erreurs

```python
import traceback
from gsql.database import Database
from gsql.exceptions import SQLExecutionError, TransactionError

def safe_execute_example():
    """Exemple avec gestion complète des erreurs"""
    db = None
    try:
        db = Database(db_path=":memory:")
        
        # Créer plusieurs tables
        db.execute("""
            CREATE TABLE departments (
                id INTEGER PRIMARY KEY,
                name TEXT NOT NULL
            )
        """)
        
        db.execute("""
            CREATE TABLE employees (
                id INTEGER PRIMARY KEY,
                name TEXT NOT NULL,
                department_id INTEGER,
                FOREIGN KEY (department_id) 
                REFERENCES departments(id) ON DELETE SET NULL
            )
        """)
        
        # Insérer des données liées
        db.execute("INSERT INTO departments (id, name) VALUES (1, 'IT')")
        db.execute("INSERT INTO departments (id, name) VALUES (2, 'HR')")
        
        db.execute(
            "INSERT INTO employees (id, name, department_id) VALUES (?, ?, ?)",
            [101, "Alice Smith", 1]
        )
        
        # Requête JOIN
        result = db.execute("""
            SELECT e.name, d.name as department
            FROM employees e
            JOIN departments d ON e.department_id = d.id
            ORDER BY e.name
        """)
        
        print("Employés par département:")
        for row in result['rows']:
            print(f"- {row['name']} ({row['department']})")
            
    except SQLExecutionError as e:
        print(f"Erreur SQL: {e}")
        print("Détails:", e.args)
        
    except Exception as e:
        print(f"Erreur inattendue: {e}")
        traceback.print_exc()
        
    finally:
        if db:
            db.close()
            print("Base de données fermée")

if __name__ == "__main__":
    safe_execute_example()
```

---

## ⚙️ Configuration

Fichier de configuration

GSQL cherche automatiquement un fichier de configuration dans cet ordre :

1. Chemin spécifié via --config
2. ~/.gsql/config.yaml
3. ./gsql_config.yaml
4. Valeurs par défaut internes

Format du fichier config.yaml

```yaml
# ~/.gsql/config.yaml
database:
  default_path: "~/.gsql/default.db"  # Base par défaut
  enable_wal: true                     # Mode Write-Ahead Logging
  journal_mode: "WAL"                  # Mode journal
  synchronous: "NORMAL"                # Synchronisation
  cache_size: -2000                    # Taille du cache en KB
  
performance:
  buffer_pool_size: 100                # Pages dans le buffer pool
  query_cache_size: 100                # Nombre de requêtes en cache
  auto_vacuum: true                    # Nettoyage automatique
  optimize_on_close: true              # Optimisation à la fermeture
  
shell:
  colors: true                         # Coloration syntaxique
  autocomplete: true                   # Auto-complétion
  history_size: 1000                   # Taille de l'historique
  show_transaction_status: true        # Afficher statut transactions
  prompt_format: "[GSQL] > "           # Format du prompt
  
logging:
  level: "INFO"                        # Niveau de log
  file: "~/.gsql/gsql.log"             # Fichier de log
  max_size: "10MB"                     # Taille max du fichier
  backup_count: 5                      # Nombre de backups
  
backup:
  auto_backup: true                    # Sauvegarde automatique
  backup_interval: 86400               # Intervalle en secondes (24h)
  backup_dir: "~/.gsql/backups"        # Répertoire de sauvegarde
  keep_backups: 30                     # Garder les 30 derniers backups
  
advanced:
  timeout: 30.0                        # Timeout des requêtes
  detect_types: 1                      # Détection des types SQLite
  foreign_keys: true                   # Activation des clés étrangères
  busy_timeout: 5000                   # Timeout en cas de contention
```

Configuration par programme

```python
from gsql.database import Database
import json

# Configuration avancée
config = {
    'database': {
        'path': 'custom.db',
        'enable_wal': True,
        'cache_size': -5000,  # 5MB
    },
    'performance': {
        'buffer_pool_size': 200,
        'query_cache_size': 200,
    }
}

db = Database.from_config(config)

# Ou via fichier JSON
with open('custom_config.json', 'w') as f:
    json.dump(config, f, indent=2)

db = Database(config_file='custom_config.json')
```

Variables d'environnement

```bash
# Variables d'environnement supportées
export GSQL_DB_PATH="/path/to/database.db"
export GSQL_ENABLE_WAL="true"
export GSQL_LOG_LEVEL="DEBUG"
export GSQL_CONFIG_PATH="~/.gsql/config.yaml"
export GSQL_CACHE_SIZE="100"
export GSQL_AUTO_BACKUP="true"
export GSQL_BACKUP_DIR="~/backups/gsql"
```

---

## 🔧 API Référence

Classe Database

```python
class Database:
    def __init__(self, db_path=None, **kwargs):
        """Initialise une nouvelle instance de base de données.
        
        Args:
            db_path: Chemin vers le fichier de base de données.
                     ":memory:" pour une base en mémoire.
                     None pour utiliser le chemin par défaut.
            base_dir: Répertoire de base pour les fichiers GSQL
            buffer_pool_size: Taille du buffer pool (défaut: 100)
            enable_wal: Activer le mode WAL (défaut: True)
            auto_recovery: Activer la récupération automatique
            create_default_tables: Créer les tables par défaut
            config_file: Chemin vers un fichier de configuration
        """
    
    def execute(self, sql, params=None, use_cache=True, timeout=None):
        """Exécute une requête SQL.
        
        Args:
            sql: Requête SQL à exécuter
            params: Paramètres pour la requête (tuple ou dict)
            use_cache: Utiliser le cache pour cette requête
            timeout: Timeout en secondes
            
        Returns:
            Dict avec les clés:
                - success: Booléen indiquant le succès
                - rows: Liste des résultats (pour SELECT)
                - columns: Noms des colonnes (pour SELECT)
                - count: Nombre de lignes retournées
                - lastrowid: ID de la dernière ligne insérée
                - rows_affected: Nombre de lignes affectées
                - execution_time: Temps d'exécution en secondes
                - type: Type de requête (select, insert, etc.)
                - message: Message descriptif
                
        Raises:
            SQLExecutionError: Si la requête échoue
            SQLSyntaxError: Si la syntaxe SQL est invalide
        """
    
    def execute_script(self, sql_script):
        """Exécute un script SQL multi-requêtes.
        
        Args:
            sql_script: Script SQL contenant plusieurs requêtes
            
        Returns:
            Liste des résultats pour chaque requête
        """
    
    def begin_transaction(self, isolation_level="DEFERRED"):
        """⚠️ BUG CONNU - Workaround nécessaire
        Démarre une nouvelle transaction.
        
        Workaround recommandé:
            db.execute("BEGIN IMMEDIATE TRANSACTION")
        """
    
    def commit_transaction(self, tid):
        """⚠️ BUG CONNU - Workaround nécessaire
        Valide une transaction.
        
        Workaround recommandé:
            db.execute("COMMIT")
        """
    
    def rollback_transaction(self, tid, to_savepoint=None):
        """⚠️ BUG CONNU - Workaround nécessaire
        Annule une transaction.
        
        Workaround recommandé:
            db.execute("ROLLBACK")
            # ou
            db.execute(f"ROLLBACK TO SAVEPOINT {to_savepoint}")
        """
    
    def transaction(self, isolation_level="DEFERRED"):
        """Context manager pour les transactions.
        
        Usage:
            with db.transaction() as tx:
                db.execute("INSERT ...")
                db.execute("UPDATE ...")
        """
    
    def backup(self, backup_path=None, compress=True):
        """Crée une sauvegarde de la base de données.
        
        Args:
            backup_path: Chemin du fichier de sauvegarde
            compress: Compresser la sauvegarde avec gzip
            
        Returns:
            Dict avec les informations de sauvegarde
        """
    
    def restore(self, backup_file):
        """Restaure la base de données depuis une sauvegarde.
        
        Args:
            backup_file: Chemin vers le fichier de sauvegarde
            
        Returns:
            Dict avec le résultat de la restauration
        """
    
    def optimize(self):
        """Optimise la base de données.
        
        Exécute VACUUM, ANALYZE et nettoie les caches.
        """
    
    def check_health(self):
        """Vérifie la santé de la base de données.
        
        Returns:
            Dict avec le statut de santé et les métriques
        """
    
    def close(self):
        """Ferme la base de données proprement.
        
        Sauvegarde les caches et libère les ressources.
        """
    
    @property
    def stats(self):
        """Retourne les statistiques courantes.
        
        Returns:
            Dict avec les statistiques d'utilisation
        """
    
    @property
    def is_open(self):
        """Vérifie si la base de données est ouverte."""
    
    @property
    def tables(self):
        """Liste des tables dans la base de données.
        
        Returns:
            Liste des noms de tables
        """
```

Fonctions utilitaires

```python
# Créer une instance de base de données
from gsql.database import create_database, connect

# Méthode 1: Factory function
db = create_database(
    path="app.db",
    base_dir="~/.gsql",
    buffer_pool_size=200
)

# Méthode 2: Fonction connect (style SQLAlchemy)
db = connect("sqlite:///app.db")  # Syntaxe URI
db = connect(":memory:")          # Base en mémoire
db = connect("app.db")            # Fichier local

# Récupérer l'instance par défaut
from gsql.database import get_default_database, set_default_database

db = get_default_database()  # Retourne None si pas défini
set_default_database(db)     # Définit l'instance par défaut

# Exécuter des scripts SQL
from gsql.database import execute_script_file

result = execute_script_file("setup.sql", db_path="app.db")

# Backup et restauration
from gsql.database import backup_database, restore_database

backup_file = backup_database("app.db", backup_dir="~/backups")
restore_database("app.db", backup_file)
```

## Classes d'exception

```python
# Hiérarchie des exceptions
GSQLBaseException
├── SQLSyntaxError          # Erreur de syntaxe SQL
├── SQLExecutionError       # Erreur d'exécution SQL
│   ├── ConstraintViolationError  # Violation de contrainte
│   ├── TransactionError    # Erreur de transaction
│   └── StorageError        # Erreur de stockage
├── FunctionError           # Erreur dans une fonction
├── BufferPoolError         # Erreur dans le buffer pool
└── ConfigurationError      # Erreur de configuration

# Utilisation
from gsql.exceptions import SQLExecutionError, ConstraintViolationError

try:
    db.execute("INSERT INTO users (id, name) VALUES (1, 'Alice')")
    db.execute("INSERT INTO users (id, name) VALUES (1, 'Bob')")  # Duplicate key
except ConstraintViolationError as e:
    print(f"Violation de contrainte: {e}")
    print(f"Contrainte: {e.constraint_name}")
    print(f"Table: {e.table_name}")
except SQLExecutionError as e:
    print(f"Erreur SQL: {e}")
    print(f"Requête: {e.sql}")
    print(f"Paramètres: {e.params}")
except Exception as e:
    print(f"Erreur inattendue: {e}")
```

---

## 🐛 Bugs connus et solutions

Bug #1: API Transactionnelle

Problème : db.begin_transaction() et db.commit_transaction() ne fonctionnent pas correctement.

Workaround :

```python
# ❌ NE PAS UTILISER
# tid = db.begin_transaction()
# db.commit_transaction(tid)

# ✅ UTILISER CE WORKAROUND
# Transaction simple
db.execute("BEGIN IMMEDIATE TRANSACTION")
try:
    # Vos opérations SQL...
    db.execute("UPDATE table1 SET col = 'value'")
    db.execute("INSERT INTO table2 VALUES (1, 2)")
    db.execute("COMMIT")
    print("Transaction réussie")
except Exception as e:
    db.execute("ROLLBACK")
    print(f"Transaction échouée: {e}")

# Savepoints
db.execute("SAVEPOINT sp1")
try:
    db.execute("INSERT INTO temp VALUES (1)")
    # Si erreur, on peut rollback au savepoint
    # db.execute("ROLLBACK TO SAVEPOINT sp1")
    db.execute("RELEASE SAVEPOINT sp1")
except:
    db.execute("ROLLBACK TO SAVEPOINT sp1")
```

## Bug #2: Parsing des guillemets

Problème : Le shell interactif peut avoir des problèmes avec les guillemets complexes.

Solutions :

1. Éviter les guillemets imbriqués dans le shell
2. Utiliser des scripts Python pour les requêtes complexes
3. Échapper les guillemets correctement
4. Utiliser des paramètres au lieu de concaténation

```python
# ❌ Problématique dans le shell
# gsql> SELECT * FROM users WHERE name = "John's"

# ✅ Utiliser des paramètres
db.execute(
    "SELECT * FROM users WHERE name = ?",
    ["John's"]  # Géré automatiquement
)

# ✅ Échapper les guillemets
db.execute("SELECT * FROM users WHERE name = 'John''s'")
```

Bug #3: Cache incohérent après DROP TABLE

Problème : Le cache peut devenir obsolète après certaines opérations DDL.

Solution :

```python
# Vider manuellement le cache si nécessaire
db.execute("DROP TABLE IF EXISTS old_table", use_cache=False)

# Ou désactiver le cache temporairement
original_cache = db.config.get('use_cache', True)
db.config['use_cache'] = False
try:
    db.execute("DROP TABLE old_table")
    db.execute("ALTER TABLE new_table ADD COLUMN new_column TEXT")
finally:
    db.config['use_cache'] = original_cache
```

## Bug #4: Problèmes avec les tables par défaut

Problème : Les tables users, products, orders, logs créées automatiquement peuvent causer des conflits.

Solution :

```python
# Désactiver la création des tables par défaut
db = Database(create_default_tables=False)

# Ou renommer vos tables pour éviter les conflits
db.execute("CREATE TABLE app_users (...)")
db.execute("CREATE TABLE app_products (...)")
```

---

## 🔍 Dépannage

Problèmes courants

1. "database is locked"

```python
# Solution: Augmenter le timeout
db = Database(
    db_path="busy.db",
    timeout=30.0,           # Timeout de 30 secondes
    busy_timeout=10000      # 10 secondes pour les contentions
)

# Ou utiliser le mode WAL
db = Database(enable_wal=True)
```

2. "disk I/O error" ou "readonly database"

```bash
# Vérifier les permissions
ls -la mydatabase.db

# Vérifier l'espace disque
df -h .

# Vérifier si le fichier est verrouillé
lsof mydatabase.db

# Essayer la récupération automatique
db = Database(auto_recovery=True)
```

## 3. Problèmes de performance

```python
# Activer le cache
db = Database(buffer_pool_size=500)  # Augmenter la taille du cache

# Utiliser le mode WAL pour les écritures concurrentes
db = Database(enable_wal=True)

# Activer les optimisations SQLite
db.execute("PRAGMA optimize")
db.execute("PRAGMA analysis_limit=1000")
db.execute("PRAGMA cache_size=-10000")  # 10MB cache
```

## 4. Erreurs d'encodage

```python
# Forcer l'encodage UTF-8
import sys
import io

sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')

# Ou configurer SQLite pour UTF-8
db.execute("PRAGMA encoding = 'UTF-8'")
```

Journalisation et debugging

```python
import logging

# Configurer le logging détaillé
logging.basicConfig(
    level=logging.DEBUG,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('gsql_debug.log'),
        logging.StreamHandler()
    ]
)

# Activer le logging SQLite
db.execute("PRAGMA foreign_keys = ON")
db.execute("PRAGMA temp_store = MEMORY")
db.execute("PRAGMA journal_mode = WAL")

# Capturer les warnings
import warnings
warnings.filterwarnings('always', category=UserWarning)
```

Outils de diagnostic

```python
def diagnose_database(db):
    """Fonction de diagnostic complète"""
    print("=== DIAGNOSTIC GSQL ===")
    
    # Informations de base
    print(f"Version GSQL: {gsql.__version__}")
    print(f"Base de données: {db.db_path}")
    print(f"Statut: {'OUVERTE' if db.is_open else 'FERMÉE'}")
    
    # Statistiques
    stats = db.stats
    print(f"\nStatistiques:")
    print(f"- Requêtes exécutées: {stats.get('queries_executed', 0)}")
    print(f"- Cache hits: {stats.get('queries_cached', 0)}")
    print(f"- Ratio cache: {stats.get('cache_hit_ratio', 0):.1%}")
    print(f"- Erreurs: {stats.get('errors', 0)}")
    
    # Santé de la base
    health = db.check_health()
    print(f"\nSanté: {health.get('status', 'UNKNOWN')}")
    print(f"Score: {health.get('score', 0)}/100")
    
    # Tables et taille
    tables = db.tables
    print(f"\nTables ({len(tables)}):")
    for table in tables[:10]:  # Afficher les 10 premières
        result = db.execute(f"SELECT COUNT(*) as cnt FROM {table}")
        count = result['rows'][0]['cnt'] if result['rows'] else 0
        print(f"- {table}: {count} lignes")
    
    if len(tables) > 10:
        print(f"... et {len(tables) - 10} autres tables")
    
    # Recommandations
    print(f"\nRecommandations:")
    if health.get('score', 0) < 80:
        print("- Exécutez db.optimize() pour améliorer les performances")
    if stats.get('cache_hit_ratio', 0) < 0.5:
        print("- Augmentez buffer_pool_size dans la configuration")
    if not db.config.get('enable_wal', False):
        print("- Activez enable_wal=True pour de meilleures performances")

# Utilisation
diagnose_database(db)
```

---

## 🧪 Tests et Qualité

Structure des tests

```
gsql/tests/
├── unit/                    # Tests unitaires
│   ├── test_database.py    # Tests de la classe Database
│   ├── test_parser.py      # Tests du parseur SQL
│   ├── test_storage.py     # Tests du stockage
│   └── test_exceptions.py  # Tests des exceptions
├── integration/            # Tests d'intégration
│   ├── test_cli.py        # Tests du CLI
│   ├── test_transactions.py # Tests transactionnels
│   └── test_performance.py # Tests de performance
├── fixtures/              # Données de test
│   ├── sample_data.sql
│   └── test_config.yaml
└── conftest.py           # Configuration pytest
```

## Exécuter les tests

```bash
# Tous les tests
pytest tests/

# Tests spécifiques
pytest tests/unit/test_database.py -v
pytest tests/integration/ -k "transaction"

# Avec couverture
coverage run -m pytest tests/
coverage report -m
coverage html  # Génère un rapport HTML

# Tests de performance
python -m pytest tests/integration/test_performance.py --benchmark-only

# Tests avec différents Python
tox -e py38,py39,py310,py311

# Vérification de style
flake8 gsql/
black --check gsql/
isort --check-only gsql/
mypy gsql/
```

## Exemple de test unitaire

```python
# tests/unit/test_database.py
import pytest
import tempfile
from pathlib import Path
from gsql.database import Database
from gsql.exceptions import SQLExecutionError

class TestDatabase:
    def setup_method(self):
        """Setup avant chaque test"""
        self.temp_dir = tempfile.mkdtemp()
        self.db_path = Path(self.temp_dir) / "test.db"
        self.db = Database(db_path=str(self.db_path))
    
    def teardown_method(self):
        """Cleanup après chaque test"""
        self.db.close()
        import shutil
        shutil.rmtree(self.temp_dir, ignore_errors=True)
    
    def test_create_table(self):
        """Test création de table"""
        result = self.db.execute("""
            CREATE TABLE users (
                id INTEGER PRIMARY KEY,
                name TEXT NOT NULL
            )
        """)
        assert result['success'] == True
        assert result['type'] == 'create'
    
    def test_insert_and_select(self):
        """Test insertion et sélection"""
        # Créer la table
        self.db.execute("""
            CREATE TABLE products (
                id INTEGER PRIMARY KEY,
                name TEXT,
                price REAL
            )
        """)
        
        # Insérer des données
        insert_result = self.db.execute(
            "INSERT INTO products (name, price) VALUES (?, ?)",
            ["Laptop", 999.99]
        )
        assert insert_result['success'] == True
        assert insert_result['lastrowid'] == 1
        
        # Sélectionner
        select_result = self.db.execute(
            "SELECT * FROM products WHERE price > ?",
            [500.0],
            use_cache=True
        )
        assert select_result['success'] == True
        assert select_result['count'] == 1
        assert select_result['rows'][0]['name'] == "Laptop"
    
    def test_transaction_workaround(self):
        """Test du workaround pour les transactions"""
        self.db.execute("CREATE TABLE accounts (id INT, balance REAL)")
        
        # Workaround pour transaction
        self.db.execute("BEGIN IMMEDIATE TRANSACTION")
        try:
            self.db.execute(
                "INSERT INTO accounts VALUES (?, ?)",
                [1, 100.0]
            )
            self.db.execute(
                "INSERT INTO accounts VALUES (?, ?)",
                [2, 200.0]
            )
            self.db.execute("COMMIT")
            success = True
        except Exception:
            self.db.execute("ROLLBACK")
            success = False
        
        assert success == True
        
        # Vérifier les données
        result = self.db.execute("SELECT SUM(balance) as total FROM accounts")
        assert result['rows'][0]['total'] == 300.0
    
    def test_error_handling(self):
        """Test gestion des erreurs"""
        with pytest.raises(SQLExecutionError) as exc_info:
            self.db.execute("INVALID SQL SYNTAX")
        
        assert "syntax error" in str(exc_info.value).lower()
    
    def test_backup_and_restore(self):
        """Test sauvegarde et restauration"""
        # Créer des données de test
        self.db.execute("CREATE TABLE test (id INT, data TEXT)")
        self.db.execute(
            "INSERT INTO test VALUES (?, ?)",
            [1, "test data"]
        )
        
        # Sauvegarder
        backup_result = self.db.backup()
        assert backup_result['success'] == True
        
        # Créer une nouvelle instance et restaurer
        new_db_path = Path(self.temp_dir) / "restored.db"
        new_db = Database(db_path=str(new_db_path))
        
        restore_result = new_db.restore(backup_result['backup_file'])
        assert restore_result['success'] == True
        
        # Vérifier les données restaurées
        result = new_db.execute("SELECT * FROM test")
        assert result['count'] == 1
        assert result['rows'][0]['data'] == "test data"
        
        new_db.close()
```

## Tests de performance

```python
# tests/integration/test_performance.py
import time
import statistics
import pytest
from gsql.database import Database

class TestPerformance:
    @pytest.mark.benchmark
    def test_insert_performance(self):
        """Test performance d'insertion"""
        db = Database(db_path=":memory:")
        db.execute("CREATE TABLE perf_test (id INT, value TEXT)")
        
        times = []
        for i in range(1000):
            start = time.perf_counter()
            db.execute(
                "INSERT INTO perf_test VALUES (?, ?)",
                [i, f"value_{i}"]
            )
            times.append(time.perf_counter() - start)
        
        avg_time = statistics.mean(times)
        print(f"Temps moyen d'insertion: {avg_time*1000:.2f}ms")
        print(f"Insertions par seconde: {1/avg_time:.0f}")
        
        assert avg_time < 0.01  # Moins de 10ms par insertion
    
    @pytest.mark.benchmark
    def test_cache_performance(self):
        """Test performance du cache"""
        db = Database(db_path=":memory:", buffer_pool_size=100)
        db.execute("CREATE TABLE cache_test (id INT PRIMARY KEY, data TEXT)")
        
        # Remplir la table
        for i in range(100):
            db.execute(
                "INSERT INTO cache_test VALUES (?, ?)",
                [i, f"data_{i}"]
            )
        
        # Premier SELECT (sans cache)
        start = time.perf_counter()
        result1 = db.execute(
            "SELECT * FROM cache_test WHERE id < 50",
            use_cache=True
        )
        time_without_cache = time.perf_counter() - start
        
        # Deuxième SELECT (avec cache)
        start = time.perf_counter()
        result2 = db.execute(
            "SELECT * FROM cache_test WHERE id < 50",
            use_cache=True
        )
        time_with_cache = time.perf_counter() - start
        
        improvement = time_without_cache / time_with_cache
        print(f"Amélioration avec cache: {improvement:.1f}x")
        
        assert improvement > 5  # Au moins 5x plus rapide avec cache
    
    @pytest.mark.benchmark
    def test_concurrent_access(self):
        """Test accès concurrents"""
        import threading
        
        db = Database(db_path=":memory:", enable_wal=True)
        db.execute("CREATE TABLE concurrent (id INT, counter INT)")
        
        results = []
        lock = threading.Lock()
        
        def worker(worker_id):
            """Fonction exécutée par chaque thread"""
            local_db = Database(db_path=":memory:")  # Connexion séparée
            try:
                for i in range(100):
                    local_db.execute(
                        "INSERT INTO concurrent VALUES (?, ?)",
                        [worker_id, i]
                    )
                with lock:
                    results.append(f"Worker {worker_id} terminé")
            finally:
                local_db.close()
        
        # Lancer 10 threads
        threads = []
        for i in range(10):
            t = threading.Thread(target=worker, args=(i,))
            threads.append(t)
            t.start()
        
        # Attendre la fin
        for t in threads:
            t.join()
        
        # Vérifier les résultats
        final_count = db.execute("SELECT COUNT(*) as cnt FROM concurrent")
        print(f"Insertions totales: {final_count['rows'][0]['cnt']}")
        
        assert len(results) == 10  # Tous les threads ont terminé
```

---

## 🚀 Déploiement

Configuration de production

```yaml
# production_config.yaml
database:
  path: "/var/lib/gsql/production.db"
  enable_wal: true
  journal_mode: "WAL"
  synchronous: "NORMAL"
  cache_size: -100000  # 100MB cache
  busy_timeout: 30000  # 30 secondes
  
performance:
  buffer_pool_size: 1000
  query_cache_size: 500
  auto_vacuum: "FULL"
  optimize_on_close: true
  
backup:
  auto_backup: true
  backup_interval: 3600  # Toutes les heures
  backup_dir: "/var/backups/gsql"
  keep_backups: 168      # 7 jours (24 * 7)
  compress: true
  
monitoring:
  stats_interval: 60     # Collecter les stats toutes les 60s
  alert_on_error: true
  log_queries: false     # Ne pas logger toutes les requêtes
  max_query_log_size: "100MB"
  
security:
  encrypt_database: false  # À activer si besoin de chiffrement
  backup_encryption: true
  access_log: "/var/log/gsql/access.log"
```

Docker en production

```dockerfile
# Dockerfile.production
FROM python:3.11-slim

# Installer les dépendances système
RUN apt-get update && apt-get install -y \
    sqlite3 \
    && rm -rf /var/lib/apt/lists/*

# Créer un utilisateur non-root
RUN useradd -m -u 1000 gsql && \
    mkdir -p /var/lib/gsql /var/log/gsql && \
    chown -R gsql:gsql /var/lib/gsql /var/log/gsql

# Installer GSQL
COPY --chown=gsql:gsql . /app
WORKDIR /app
RUN pip install --no-cache-dir -e .

# Configuration
COPY production_config.yaml /etc/gsql/config.yaml
RUN chown gsql:gsql /etc/gsql/config.yaml

# Volumes persistants
VOLUME ["/var/lib/gsql", "/var/log/gsql", "/var/backups/gsql"]

# Ports (si API HTTP)
EXPOSE 8080

# Santé check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD python -c "from gsql.database import Database; \
    db = Database('/var/lib/gsql/production.db'); \
    db.execute('SELECT 1'); db.close()" || exit 1

# Exécuter en tant qu'utilisateur non-root
USER gsql

# Point d'entrée
ENTRYPOINT ["gsql"]
CMD ["--config", "/etc/gsql/config.yaml"]
```

## Docker Compose

```yaml
# docker-compose.yml
version: '3.8'

services:
  gsql:
    build:
      context: .
      dockerfile: Dockerfile.production
    image: gsql:latest
    container_name: gsql-database
    restart: unless-stopped
    environment:
      - GSQL_ENV=production
      - TZ=Europe/Paris
    volumes:
      - gsql_data:/var/lib/gsql
      - gsql_backups:/var/backups/gsql
      - gsql_logs:/var/log/gsql
      - ./config/production.yaml:/etc/gsql/config.yaml:ro
    ports:
      - "8080:8080"  # Si API HTTP
    healthcheck:
      test: ["CMD", "python", "-c", "from gsql.database import Database; db=Database('/var/lib/gsql/production.db'); db.execute('SELECT 1'); db.close()"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    deploy:
      resources:
        limits:
          memory: 1G
        reservations:
          memory: 512M
  
  backup:
    image: alpine:latest
    container_name: gsql-backup
    restart: on-failure:3
    depends_on:
      - gsql
    volumes:
      - gsql_data:/source:ro
      - backup_storage:/backup
    command: >
      sh -c "
      while true; do
        timestamp=$$(date +%Y%m%d_%H%M%S)
        sqlite3 /source/production.db '.backup /backup/backup_$${timestamp}.db'
        gzip /backup/backup_$${timestamp}.db
        find /backup -name '*.db.gz' -mtime +7 -delete
        sleep 3600
      done"
  
  monitor:
    image: python:3.11-slim
    container_name: gsql-monitor
    restart: unless-stopped
    depends_on:
      - gsql
    volumes:
      - ./monitor.py:/app/monitor.py
      - gsql_logs:/logs:ro
    command: python /app/monitor.py
    environment:
      - GSQL_DB_PATH=/logs/production.db

volumes:
  gsql_data:
    driver: local
  gsql_backups:
    driver: local
  gsql_logs:
    driver: local
  backup_storage:
    driver: local
```

## Surveillance et monitoring

```python
# monitor.py
import time
import json
import logging
from datetime import datetime
from pathlib import Path
from gsql.database import Database

class GSQLMonitor:
    def __init__(self, db_path, config_path="monitor_config.yaml"):
        self.db_path = db_path
        self.config = self.load_config(config_path)
        self.setup_logging()
        
    def load_config(self, config_path):
        """Charger la configuration du monitoring"""
        default_config = {
            'interval': 60,  # secondes
            'metrics': ['queries', 'cache', 'transactions', 'errors'],
            'alerts': {
                'high_error_rate': 0.05,  # 5%
                'low_cache_hit': 0.3,      # 30%
                'slow_query': 1.0,         # 1 seconde
            },
            'output': {
                'console': True,
                'file': 'monitor.log',
                'json': 'metrics.json'
            }
        }
        
        if Path(config_path).exists():
            import yaml
            with open(config_path) as f:
                user_config = yaml.safe_load(f)
                default_config.update(user_config)
        
        return default_config
    
    def setup_logging(self):
        """Configurer le logging"""
        logging.basicConfig(
            level=logging.INFO,
            format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
            handlers=[
                logging.FileHandler(self.config['output']['file']),
                logging.StreamHandler() if self.config['output']['console'] else None
            ]
        )
        self.logger = logging.getLogger('GSQLMonitor')
    
    def collect_metrics(self, db):
        """Collecter les métriques"""
        metrics = {
            'timestamp': datetime.now().isoformat(),
            'database': str(self.db_path),
        }
        
        # Statistiques GSQL
        stats = db.stats
        metrics.update({
            'queries_executed': stats.get('queries_executed', 0),
            'queries_cached': stats.get('queries_cached', 0),
            'cache_hit_ratio': stats.get('cache_hit_ratio', 0),
            'transactions': stats.get('transactions_total', 0),
            'errors': stats.get('errors', 0),
            'active_transactions': len(db.active_transactions),
        })
        
        # Santé de la base
        health = db.check_health()
        metrics.update({
            'health_status': health.get('status', 'UNKNOWN'),
            'health_score': health.get('score', 0),
        })
        
        # Métriques SQLite
        result = db.execute("PRAGMA stats")
        if result['success'] and result['rows']:
            for row in result['rows']:
                metrics[f"sqlite_{row['stat']}"] = row['value']
        
        return metrics
    
    def check_alerts(self, metrics):
        """Vérifier les alertes"""
        alerts = []
        
        # Taux d'erreur élevé
        if metrics.get('queries_executed', 0) > 0:
            error_rate = metrics['errors'] / metrics['queries_executed']
            if error_rate > self.config['alerts']['high_error_rate']:
                alerts.append({
                    'level': 'ERROR',
                    'message': f"Taux d'erreur élevé: {error_rate:.1%}",
                    'metric': 'error_rate',
                    'value': error_rate
                })
        
        # Cache hit ratio bas
        cache_hit = metrics.get('cache_hit_ratio', 0)
        if cache_hit < self.config['alerts']['low_cache_hit']:
            alerts.append({
                'level': 'WARNING',
                'message': f"Ratio cache bas: {cache_hit:.1%}",
                'metric': 'cache_hit_ratio',
                'value': cache_hit
            })
        
        # Nombre de transactions actives
        active_tx = metrics.get('active_transactions', 0)
        if active_tx > 10:
            alerts.append({
                'level': 'WARNING',
                'message': f"Nombre élevé de transactions actives: {active_tx}",
                'metric': 'active_transactions',
                'value': active_tx
            })
        
        return alerts
    
    def run(self):
        """Exécuter le monitoring"""
        self.logger.info("Démarrage du monitoring GSQL")
        
        while True:
            try:
                db = Database(db_path=self.db_path)
                
                # Collecter les métriques
                metrics = self.collect_metrics(db)
                
                # Vérifier les alertes
                alerts = self.check_alerts(metrics)
                
                # Journaliser
                self.log_metrics(metrics)
                
                # Gérer les alertes
                for alert in alerts:
                    self.handle_alert(alert)
                
                # Sauvegarder en JSON
                if self.config['output']['json']:
                    self.save_json(metrics)
                
                db.close()
                
            except Exception as e:
                self.logger.error(f"Erreur lors du monitoring: {e}")
            
            # Attendre l'intervalle
            time.sleep(self.config['interval'])
    
    def log_metrics(self, metrics):
        """Journaliser les métriques"""
        log_msg = (
            f"Stats - "
            f"Queries: {metrics.get('queries_executed', 0)} "
            f"(Cache: {metrics.get('cache_hit_ratio', 0):.1%}) "
            f"Errors: {metrics.get('errors', 0)} "
            f"Health: {metrics.get('health_score', 0)}/100"
        )
        self.logger.info(log_msg)
    
    def handle_alert(self, alert):
        """Gérer une alerte"""
        if alert['level'] == 'ERROR':
            self.logger.error(f"ALERTE: {alert['message']}")
            # Ici, vous pourriez envoyer un email, une notification, etc.
        elif alert['level'] == 'WARNING':
            self.logger.warning(f"AVERTISSEMENT: {alert['message']}')
    
    def save_json(self, metrics):
        """Sauvegarder les métriques en JSON"""
        output_file = Path(self.config['output']['json'])
        
        # Charger les métriques existantes
        if output_file.exists():
            with open(output_file) as f:
                existing_data = json.load(f)
        else:
            existing_data = {'metrics': []}
        
        # Ajouter les nouvelles métriques
        existing_data['metrics'].append(metrics)
        
        # Garder seulement les dernières 1000 entrées
        if len(existing_data['metrics']) > 1000:
            existing_data['metrics'] = existing_data['metrics'][-1000:]
        
        # Sauvegarder
        with open(output_file, 'w') as f:
            json.dump(existing_data, f, indent=2, default=str)

if __name__ == "__main__":
    monitor = GSQLMonitor("/var/lib/gsql/production.db")
    monitor.run()
```

---

## 🤝 Contribution

Processus de contribution

1. Signaler un bug : Utilisez le template d'issue sur GitHub
2. Proposer une fonctionnalité : Créez une issue "Feature Request"
3. Soumettre un correctif : Fork → Branche → Code → Tests → Pull Request

## Standards de code

```bash
# Vérifications automatiques
./scripts/check_code.sh

# Formatter le code
black gsql/
isort gsql/

# Vérifier les types
mypy gsql/

# Vérifier le style
flake8 gsql/

# Exécuter les tests
pytest tests/
```

Structure des branches

· main : Version stable
· develop : Développement en cours
· feature/* : Nouvelles fonctionnalités
· bugfix/* : Corrections de bugs
· release/* : Préparation de release

## Release Process 🏷️

1. Mettre à jour CHANGELOG.md
2. Mettre à jour la version dans setup.py
3. Mettre à jour la version dans gsql/__init__.py
4. Créer un tag Git
5. Construire et publier sur PyPI
6. Construire et publier sur Conda
7. Mettre à jour la documentation

---

## 📊 Métriques et statistiques

Métriques collectées automatiquement

```python
{
    "performance": {
        "queries_per_second": 152.3,
        "average_query_time": 0.045,
        "cache_hit_rate": 0.78,
        "transaction_rate": 12.5,
        "error_rate": 0.002
    },
    "resources": {
        "memory_usage_mb": 45.2,
        "database_size_mb": 12.7,
        "cache_size_mb": 8.3,
        "open_connections": 3
    },
    "usage": {
        "tables_count": 15,
        "total_rows": 125000,
        "most_used_tables": ["users", "orders", "products"],
        "query_types": {
            "SELECT": 0.65,
            "INSERT": 0.20,
            "UPDATE": 0.10,
            "DELETE": 0.05
        }
    }
}
```

## Dashboard de monitoring

```python
# Exemple de dashboard avec Prometheus/Grafana
from prometheus_client import Counter, Histogram, Gauge, start_http_server
import time

# Métriques Prometheus
QUERIES_TOTAL = Counter('gsql_queries_total', 'Total queries executed')
QUERIES_DURATION = Histogram('gsql_query_duration_seconds', 'Query duration')
CACHE_HITS = Counter('gsql_cache_hits_total', 'Cache hits')
CACHE_MISSES = Counter('gsql_cache_misses_total', 'Cache misses')
ACTIVE_TRANSACTIONS = Gauge('gsql_active_transactions', 'Active transactions')
DATABASE_SIZE = Gauge('gsql_database_size_bytes', 'Database size in bytes')

class PrometheusMonitor:
    def __init__(self, port=9090):
        start_http_server(port)
    
    def observe_query(self, sql, duration, cache_hit=False):
        QUERIES_TOTAL.inc()
        QUERIES_DURATION.observe(duration)
        
        if cache_hit:
            CACHE_HITS.inc()
        else:
            CACHE_MISSES.inc()
        
        # Métriques par type de requête
        query_type = self._extract_query_type(sql)
        Counter(f'gsql_queries_{query_type}_total').inc()
    
    def update_transactions(self, count):
        ACTIVE_TRANSACTIONS.set(count)
    
    def update_database_size(self, size_bytes):
        DATABASE_SIZE.set(size_bytes)
    
    def _extract_query_type(self, sql):
        sql_upper = sql.strip().upper()
        for qtype in ['SELECT', 'INSERT', 'UPDATE', 'DELETE', 'CREATE', 'DROP']:
            if sql_upper.startswith(qtype):
                return qtype.lower()
        return 'other'

# Intégration avec GSQL
import functools

def monitor_queries(func):
    """Décorateur pour monitorer les requêtes"""
    @functools.wraps(func)
    def wrapper(self, sql, *args, **kwargs):
        monitor = PrometheusMonitor()
        
        start_time = time.perf_counter()
        result = func(self, sql, *args, **kwargs)
        duration = time.perf_counter() - start_time
        
        monitor.observe_query(
            sql=sql,
            duration=duration,
            cache_hit=result.get('cached', False)
        )
        
        return result
    return wrapper

# Appliquer le décorateur
Database.execute = monitor_queries(Database.execute)
```

---

## 🔮 Feuille de route

## Version 3.10.0 (Prochaine version)

· Correction complète de l'API transactionnelle
· Amélioration du parser SQL
· Support des vues matérialisées
· Interface web d'administration
· Support de PostgreSQL en plus de SQLite

## Version 4.0.0 (Long terme)

· Support du clustering
· Réplication maître-esclave
· Chiffrement transparent des données
· Support du sharding automatique
· Interface graphique complète
· Support des bases de données distribuées
