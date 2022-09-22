# Install Docker
### School Macs:
1. Open 'Managed Software Center'
2. Search for 'Docker'
3. Install 'Docker'
4. Open 'Docker' (if already open go to Docker symbol in upper right corner and choose "Dashboard"). Make sure in advance that you have enough disk space.
5. Go to 'Settings' (wheel symbol in the upper right corner of the Window)
6. Open Tab 'Resources' -> 'Advanced'
7. Change 'Disk image location' to something on `goinfre`. If error message occurs that location is not available ("Error invoking remote method 'desktop-go-backend': Error: {"message":"no such file or directory"}"), ignore it.
8. 'Apply & Restart' and enjoy!

If this doesn't work, try reinstalling. If that doesn't fix the error, contact Staff.

### Private Computers:
Follow instructions for your system in the Docker [Documentation](https://docs.docker.com/engine/install/). No more help here, sorry...

# Run the Project
There are two docker-compose files for the project. To make development easier, the development version is called simply `docker-compose.yaml` while the production version is called `docker-compose.prod.yaml`. Make sure you have a `.env` file with all the variables filled (copy from `example.env`).

On the first start of the development version, installation can take a **long** time. Please be patient. If it doesn't crash it's still installing a bazillion node modules.
```bash
cp example.env .env
# Fill the .env with stuff now
# Thanks to the power of Makefiles you can simply run
make dev
```
For the Production version do
```bash
make prod
# or
make all
# or simply
make
```

# Install more NPM packages
```bash
docker-compose exec frontend npm install ...
# or
docker-compose exec backend npm install ...
```

# Clean your environment
```bash
# This should stop and remove all containers and networks belonging to the project
make fclean
# If you want you can now also remove the database volume (check volumes with 'docker volume ls')
docker volume rm ft_transcendence_db_data
# If you want to clean *everything* you can run
docker system prune --volumes --all
```
If you also want to remove the `node_modules` folders (for whatever reason) run
```bash
# Handle with care!
rm -rf ./frontend/node_modules ./backend/node_modules
```