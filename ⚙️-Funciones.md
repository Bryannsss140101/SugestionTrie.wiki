- **insert**: Inserta un nuevo nodo en el árbol.
  ```cpp
  Node *Trie::insert(const std::string &word, Node *node) {
    const auto index = to_index(std::tolower(word[0]));

    if (node == nullptr)
        node = new Node();

    if (word.empty()) {
        node->word_end = true;
        return node;
    }

    node->children[index] = insert(word.substr(1), node->children[index]);
    return node;
  }

- **search**: Buscar un nodo en el árbol.
  ```cpp
    bool Trie::search(const std::string &word, Node *node) {
    const auto index = to_index(std::tolower(word[0]));

    if (node == nullptr)
        return false;

    if (word.empty())
        return node->word_end;

    return search(word.substr(1), node->children[index]);
  }

- **find**: Buscar y retorna un nodo en el árbol.
  ```cpp
    Node *Trie::find(const std::string &word, Node *node) {
    if (node == nullptr || word.empty())
        return node;

    const auto index = to_index(std::tolower(word[0]));
    return find(word.substr(1), node->children[index]);
  }

- **DFS**: Busqueda en profundidad apartir de un nodo.
  ```cpp
    void Trie::DFS(const std::string &prefix, Node *node, std::vector<std::string> &words) {
    if (node == nullptr)
        return;

    if (node->word_end)
        words.push_back(prefix);

    for (int i = 0; i < 27; ++i)
        if (node->children[i] != nullptr) {
            const char c = i == 26 ? ' ' : 'a' + i;
            DFS(prefix + c, node->children[i], words);
        }
    }