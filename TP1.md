-- on crée une table tags, classique, en pensant bien au default sur usable !
-- à noter que SQLite est capricieux et a besoin que le champ soit integer not null primary key !!
create table tags(
    id integer not null primary key autoincrement,
    value text not null,
    usable boolean not null default 0    
);

-- je crée d'abord users, car projects y fait référence !
-- si vous lisez bien le TP, vous verrez qu'on DOIT modifier / ajouter des élements
-- ici, users manque d'une clef primaire
-- on peut soit ajouter un identifiant, soit utiliser une donnée exploitable
-- username semble exploitable, utilisons-le
create table users (
    username text not null primary key,
    email text not null
);

-- créons maintenant notre table projects avec la clef étrangère vers users
-- l'identifiant de la table users étant un text, notre champ owner doit être un text aussi !
-- de plus, ce champ est facultatif; il est donc default null, et pas not null !
create table projects (
    pkey text not null primary key,
    name text not null,
    owner text default null,
    constraint fk_projects_owner
    foreign key (owner)
    references users(username)
);

-- maintenant, pour lier un projet à N tags et un tag à N projets
-- on se rappelle du MLD correspondant à une relation N,N
-- et on obtient donc une table dont la clef primaire est composite des deux champs de clefs étrangères vers chaque table !
create table assigned (
    project text not null,
    tag integer not null,
    constraint pk_assigned
    primary key(project, tag),
    constraint fk_assigned_project
    foreign key(project)
    references projects(pkey),
    constraint fk_assigned_tag
    foreign key(tag)
    references tags(id)
);

-- maintenant, insérons quelques données de test
-- à noter que nos chaînes de caractères DOIVENT être entourées de guillemets
-- SQLite a tendance à être strict sur l'usage de guillemets et a BESOIN de guillemets simples ( ' )
-- d'autres SGBDR autorisent également les guillemets doubles ( " )
insert into tags (value, usable)
values('C', 0),
('C++', 1);

-- insérons un utilisateur...
insert into users(username, email)
values('github', 'rrrr');

-- maintenant, insérons un projet : le champ owner étant une référence à l'username, on peut directement saisir l'username
insert into projects(pkey, name, owner)
values('github', 'Github platform', 'github');

-- ici, ça se complique : comme l'identifiant de tags est automatiquement généré
-- on ne peut pas connaître en avance les valeurs d'identifiants pour un tag, C par exemple
-- on doit donc effectuer un select pour d'abord obtenir les ID
select * from tags where value='C' or value='C++';

-- on obtient les IDs; par exemple 1 et 2, on peut donc construire la requête
insert into assigned(project, tag)
values('github', 2),('github', 1);

-- nous allons voir ensemble bientôt comment faire cette insertion ET la sélection en même temps !
