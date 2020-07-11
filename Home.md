Welcome to the git-art wiki!

Example curl requests:

#### `pattern:word`
curl -X POST -d "{\"name\":\"foobar\", \"email\":\"foo@foo.com\", \"pattern\":\"word\", \"word\":\"foobar\", \"year\":2000, \"repoName\":\"foobar\"}" --output output.zip http://localhost:8080/make-art

#### `pattern:matrix`
curl -v -X POST -d '{"name":"foobar", "email":"foo@foo.com", "pattern":"matrix", "year":"2000", "repoName":"foobar", "matrix":{ "matrix":[ [0,0,0,1,0,0,0], [0,0,0,1,1,1,1], [0,0,0,1,0,0,0] ]}}' --output output.zip http://localhost:8080/make-art
