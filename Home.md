Welcome to the dataslice wiki!
page_result <- seq(1, 96, by = 48)

df <- data.frame()

for (page_result in seq(1, 96, by = 48)) {
  link = paste0("https://bolsos.mercadolibre.com.ar/carteras-billeteras-rinoneras/ri%C3%B1onera_Desde_", page_result, "_NoIndex_True")
  page = read_html(url)
  url <- "https://listado.mercadolibre.com.ar/ri%C3%B1onera#D[A:ri%C3%B1onera]"
  pagina <- read_html(url)
  riñonera_nombres <- pagina %>%
    html_nodes(".ui-search-item__title") %>%
    html_text()
  riñonera_nombres
  riñonera_precios <- pagina %>%
    html_nodes(".ui-search-price__second-line .price-tag-fraction") %>%
    html_text()
  riñonera_precios
  }
  

df <- rbind(df, data.frame(riñonera_nombres, riñonera_precios))
df

print(paste("Paste:", page_result))

## Did not found the way to delete this 