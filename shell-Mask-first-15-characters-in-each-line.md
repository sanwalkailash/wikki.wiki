awk '{
    first=substr($0,1,15)
    gsub(/./,"X",first)
    end=substr($0,16)
    print first end
}' maid_3522.txt > 3522_masked_maid.txt