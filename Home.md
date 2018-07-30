* Para Funcionar devesse criar o banco de dado MYsql e executar o script a baixo

CREATE SCHEMA IF NOT EXISTS `daniel_ad` 
DEFAULT CHARACTER SET utf8mb4 

CREATE TABLE IF NOT EXISTS `daniel_ad`.`wipo` (
  `n_pud` VARCHAR(20) NOT NULL,
  `n_ped_int` VARCHAR(20) NOT NULL,
  `dt_pub` DATE NULL DEFAULT NULL,
  `requerentes` TEXT NULL DEFAULT NULL,
  `titulo` TEXT NULL DEFAULT NULL,
  PRIMARY KEY (`n_pud`))








