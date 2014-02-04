1. Create a blank database.

2. Run schema migrations.

   ```shell
   bundle exec rake db:migrate
   ```

3. Import the initial seed files: [download](https://github.com/downloads/alphagov/trade-tariff-backend/taric-initial-load.tar.gz) (~13 hours).

    ```shell
    time bundle exec rake importer:taric:import TARGET=OBEXTACT.xml
    time bundle exec rake importer:taric:import TARGET=OBEXTACTEN.xml
    ```
4. Load support data like CHIEF standing data, standing national data, various notes.

    ```shell
    bundle exec rake tariff:remove
    bundle exec rake tariff:install
    ```

5. [Import CHIEF initial seed files](https://github.com/alphagov/trade-tariff-backend/wiki/Importing-CHIEF-initial-seed-from-CSV).

6. Fix initial CHIEF records:

    ```
    bundle exec rake tariff:support:fix_chief
    ```

7. Perform initial CHIEF transformation (around 3 hours).

    ```shell
    time MODE=initial_load bundle exec rake tariff:sync:transform 
    ```

8. Synchronize with latest updates (around 7.5 hours).

    ```shell
    bundle exec rake tariff:sync:apply
    ```

9. Reindex content in ElasticSearch.

    ```shell
    bundle exec rake tariff:reindex
    ```