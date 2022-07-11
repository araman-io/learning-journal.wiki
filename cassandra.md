CREATE KEYSPACE samples
  WITH REPLICATION = { 
   'class' : 'SimpleStrategy', 
   'replication_factor' : 1 
  };
  

CREATE TABLE samples.posts_facebook (
  user_id uuid,
  post_id uuid,
  content text,
  primary key (user_id, post_id) )
WITH CLUSTERING ORDER BY (post_id DESC);
