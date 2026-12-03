# Deploy (after `vercel login` is approved)
cd /workspace/pandian/web-src
npx vercel@latest whoami            # should show the haidilao account
npx vercel@latest deploy --prod --yes --scope haidilao-pandian --name fuzhuang-pandian
# then: Project Settings > Deployment Protection > Vercel Authentication OFF (if enabled) so URL is public
