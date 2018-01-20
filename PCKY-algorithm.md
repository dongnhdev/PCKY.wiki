Thuật toán PCKY:
```
def parse
    (2..@words.length).each do |k|
      (0..k-2).to_a.reverse.each do |r|
        (1..k-1).each do |c|
          puts "k = #{k}"
          puts "(#{r},#{c}) + (#{c},#{k}) : #{(@table[r][c].contents.map(&:left))} + #{@table[c][k].contents.map(&:left)}"
          ret = trace(r, c, k)
          @table[r][k].add(ret.contents, ret.nodes)
        end
      end
    end
  end
```

Thuật toán truy ngược tạo văn phạm cnf:
```
  def unfold(node)
    if node.left.nil? and node.right.nil?
        return "#{node.type}(#{node.word})"
    end
    return "#{node.type}(#{unfold(node.left)} #{unfold(node.right)})"
  end
```

Thuật toán tính tổng xác suất của cây:

```
def tree_freq(node)
    if node.left.nil? and node.right.nil?
        return node.freq
    end
    return tree_freq(node.left) * tree_freq(node.right) * node.freq
end
```