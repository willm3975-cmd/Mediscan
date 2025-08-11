# Mediscan
cat > .gitignore <<'EOF'
node_modules
.expo
.expo-shared
dist
build
*.log
.DS_Store
EOF

git init
git add .
git commit -m "MediScan v1"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/MediScan.git
git push -u origin main